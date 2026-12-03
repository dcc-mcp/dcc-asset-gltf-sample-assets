# DCC-MCP glTF Sample Assets

<p align="center">
  <img src="docs/assets/dcc-asset-gltf-sample-assets.svg" alt="DCC-MCP · GLTF-SAMPLE-ASSETS" width="600">
</p>

## Agent workflow

AI agents should use installed package skills through the shared gateway. IDE
users may continue to use the MCP endpoint.

### Install or update the CLI

`dccmcp` is the preferred control path for shell-capable agents. The
`dcc-mcp-cli` executable remains a compatibility alias. If `dccmcp` is missing,
ask the user before installing the latest official release:

On Linux/macOS, download and inspect the installer:

```bash
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
```

After completing the inspection and obtaining the user's permission to install:

```bash
sh ./install-cli.sh
```

On Windows PowerShell, download and inspect the installer:

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
```

After completing the inspection and obtaining the user's permission to install,
run the reviewed local installer under the current execution policy:

```powershell
& .\install-cli.ps1
```

Keep an official build current through the release manifest:

```bash
dccmcp update check
dccmcp update
```

`update` checks, downloads, and stages the latest CLI for the next eligible
launch. Help, version, and read-only inspection commands do not apply a staged
update. This does not update a running `dcc-mcp-server`; update that server in
its own environment.

Use `--require-gateway` for task calls so Gateway audit/stats records them.
This fails closed instead of falling back to direct MCP. Choose one stable
`<task-id>` and pass it to every tool call with `--agent-session-id`. This sets
`_meta.agent_context.session_id`; reuse the same ID in `stats --session-id`
after the task.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
# Follow the search result next_step before calling a tool.
dccmcp call <tool-slug> --require-gateway --agent-session-id "<task-id>" --json '{"key":"value"}'
```

Follow the search result `next_step` to load a skill, describe a tool, or call
it as directed. After the task,
query `dccmcp stats --range "<task-window>" --session-id "<task-id>"` and pass only
bounded evidence to the `review_skill_improvement` prompt from
`dcc-mcp-skills-creator`.
Choose a supported `--range` covering the full task start-to-review window;
see `dccmcp stats --help`.


![Workflow showcase](docs/images/dcc-asset-gltf-sample-assets-showcase.webp)

Khronos glTF Sample Assets discovery and download tools for DCC-MCP.

This skill uses the public GitHub repository tree and raw file URLs. Set
`GITHUB_TOKEN` optionally for authenticated GitHub API requests. It is for
testing, validation, examples, and glTF feature coverage. It does not import
files into a DCC scene.

## Install

```bash
dccmcp marketplace add dcc-mcp/dcc-asset-gltf-sample-assets
dccmcp marketplace install dcc-asset-gltf-sample-assets
```

Search and file listing use the upstream recursive GitHub tree, but the skill
does not check whether GitHub truncated that response. Results can therefore be
incomplete. Search also returns at most the requested `limit` of models.

Downloads write each source file by basename and can replace an existing file in
`output_dir`. Use a separate directory for each download with the same basename;
an initially empty directory does not prevent later downloads from replacing it.

## Tools

- `search_gltf_sample_assets`
- `list_gltf_sample_files`
- `download_gltf_sample_file`

## License Notes

This wrapper is MIT licensed. Khronos sample assets have per-asset licenses and
credits in each model directory. Downloads fetch one requested file and do not
automatically include license files. Keep the downloaded model's `README.md` or
`LICENSE.md` with any copied assets.
