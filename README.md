# dcc-texture-pipeline

<p align="center">
  <img src="docs/assets/dcc-texture-pipeline.svg" alt="DCC-MCP · TEXTURE-PIPELINE" width="600">
</p>

## Agent workflow

AI agents should use installed package skills through the shared gateway. IDE
users may continue to use the MCP endpoint.

### Install or update the CLI

`dccmcp` is the preferred control path for every shell-capable agent;
`dcc-mcp-cli` remains a compatibility entry point. If `dccmcp` is missing, ask
the user before installing an official release. Download the installer to a
local file, inspect it, and only then execute it:

```bash
# Linux/macOS
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
# After reviewing the file:
sh ./install-cli.sh

# Windows PowerShell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
# After reviewing the file and subject to the current execution policy:
& .\install-cli.ps1
```

The official installer validates the release manifest and CLI SHA-256. It is
an integrity check, not a digital signature. Never pipe a remote installer
directly into a shell or bypass the machine's script execution policy.

Official release builds check for updates in the background. You can also
check explicitly. Agents must ask the user before downloading or staging an
update:

```bash
dccmcp update check
dccmcp update apply --yes
```

`update apply --yes` downloads and stages the latest CLI for the next launch.
It does not update a running `dcc-mcp-server`; update that server in its own
environment.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
# Follow the returned next_step before calling the selected tool.
dccmcp call <tool-slug> --require-gateway --agent-session-id <task-id> --json '{"key":"value"}'
```

If the package skill is not active, call
`dccmcp load-skill <skill-name> --dcc-type <host>`. After the task, query
`dccmcp stats --range 24h --session-id <task-id>` and pass only bounded
evidence to the `review_skill_improvement` prompt from
`dcc-mcp-skills-creator`. Check `stats_coverage`; a zero count does not prove
that no calls ran.


Deterministic, DCC-neutral texture processing built on OpenImageIO and
OpenColorIO. Use it between generated/downloaded source images and host
material binding.

![Texture maps moving through color conversion and mip generation toward a DCC asset](docs/images/dcc-texture-pipeline-showcase.webp)

## Included skills

- `oiio-textures`: inspect images and build tiled, mipmapped renderer textures.
- `ocio-color`: validate OCIO configs and convert pixels between named spaces.

```mermaid
flowchart LR
    S[Source texture] --> I[OIIO inspection]
    I --> C[OCIO conversion]
    C --> T[TX and MIP generation]
    T --> D[Maya Blender Houdini 3ds Max Unreal]
```

Install OpenImageIO and OpenColorIO command-line tools, then install the skill
packages through the CLI:

```bash
dccmcp load-skill oiio-textures --dcc-type python
dccmcp load-skill ocio-color --dcc-type python
```

The output path must resolve to a different file from the input. The tools do
not check whether another target already exists; choose a new output path to
avoid risking an existing file.

## PyPI status: not published

This repository is an **agent skill pack**, not a distributable Python package.
It contains no importable module under `src/` — the deliverable is the set of
markdown skill definitions under `skill/`, which agents load from the repository
or the skill marketplace rather than via `pip install`.

It is therefore intentionally **not published to PyPI**, and no release
workflow exists for that purpose.
