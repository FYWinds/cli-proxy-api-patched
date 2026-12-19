# cli-proxy-api-patched

[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) releases with a small patch set, built as
`ghcr.io/fywinds/cli-proxy-api:<upstream tag>`.

## The patch

`patches/0001-claude-oauth-tool-prefix.patch` changes how client tools are named on cloaked Claude OAuth
requests.

Upstream renames every client tool to a request-local MCP alias, `mcp__<server>__<word>_<name>`, and maps the
name back on the response. A model sometimes answers with the alias minus its `mcp__<server>__` part
(`canyon_py` for `py`); the proxy forwards that name as it is and the client rejects a tool it never declared.
Upstream treats this as model behaviour and does not restore such names
([#6848](https://github.com/router-for-me/CLIProxyAPI/issues/6848)).

The patch names tools the way [oh-my-pi](https://github.com/can1357/oh-my-pi) does instead: a `_` prefix on
the wire (`py` goes out as `_py`), removed from the response.

- A model that drops the prefix writes the declared name, so the call still arrives.
- `web_search`, `code_execution`, `text_editor` and `computer` are sent unprefixed, and so are server tools
  (typed, such as `web_fetch_20250910`).
- A name the model made up loses one `_` if it has one; the client still answers it as an unknown tool.
- Requests that were not renamed (API key, cloak off) are not touched.

The implementation is a file of its own, `internal/runtime/executor/claude_executor_omp_tool_prefix.go`, plus
its tests. The only upstream lines changed are the bodies of four wrappers in `claude_executor_request.go`:
`prepareClaudeOAuthToolNamesForUpstream`, `prepareClaudeOAuthToolNamesForUpstreamDoc`,
`restoreClaudeOAuthToolNamesFromResponse` and `restoreClaudeOAuthToolNamesFromStreamLine`.

## Builds

`.github/workflows/build.yaml` runs every six hours. When the latest upstream release has no image yet it

1. checks out that tag and applies `patches/*.patch` with `git apply --3way`,
2. fails if any code outside the patched wrappers calls the MCP alias functions,
3. runs the patch's tests (`go test ./internal/runtime/executor -run TestOmpToolPrefix`),
4. builds upstream's `Dockerfile` and pushes the image under the upstream tag.

A release that fails a step gets no image, and GitHub mails the failure. Whatever deploys the image by
version keeps running the last patched release.

Run it by hand with a tag to build a specific release: `gh workflow run build.yaml -f tag=v8.1.32`.

A push that changes the patch rebuilds the latest release under the same tag. A deployment that already
runs that tag does not pull it again; it gets the new patch with the next upstream release.

## Updating the patch

```sh
git clone -c core.autocrlf=false https://github.com/router-for-me/CLIProxyAPI upstream
cd upstream && git checkout <tag>
git apply --3way ../patches/0001-claude-oauth-tool-prefix.patch   # resolve what does not apply
go test ./internal/runtime/executor -run TestOmpToolPrefix -count=1
git add -N internal/runtime/executor/claude_executor_omp_tool_prefix*.go
git diff > ../patches/0001-claude-oauth-tool-prefix.patch
```

The checkout must have LF line endings, or the patch rewrites whole files.
