# Install the Winly plugin

These commands install the plugin package in this repository. The server URL is `https://app.sbccrm.com/bld/api/mcp`. After install, sign in to Winly when the client asks. API key setup stays in [setup.md](setup.md).

## Claude Code

```bash
claude plugin marketplace add getwinly/winly-mcp
claude plugin install winly@getwinly
```

## Gemini CLI

```bash
gemini extensions install https://github.com/getwinly/winly-mcp
```

## Antigravity CLI

```bash
agy plugin install https://github.com/getwinly/winly-mcp
```

## Kiro

Open the Powers panel, choose Add Custom Power, then Import power from GitHub, and paste this repo URL:

`https://github.com/getwinly/winly-mcp`

## Hermes

After the catalog PR merges:

```bash
hermes plugins install winly
```

## Any skills-aware agent

```bash
npx skills add getwinly/winly-mcp
```
