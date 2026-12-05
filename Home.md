# Documentation

Start with the [project README](https://github.com/thirschel/JellyBox/blob/master/README.md) for Docker and source-build quickstarts.

Read these guides on the [GitHub wiki](https://github.com/thirschel/JellyBox/wiki). Keep `docs/` as the source of truth; edit documentation here rather than on the wiki.

## Using Jellybox

- [Tool reference](https://github.com/thirschel/JellyBox/wiki/Tool-reference): one page for each of the 66 tools.
- [MCP for agents](https://github.com/thirschel/JellyBox/wiki/mcp): Settings, local HTTP, stdio, and supported tools.
- [Shared limits](https://github.com/thirschel/JellyBox/wiki/limits): text budgets, worker deadlines, and measurement units.
- [Privacy and browser behavior](https://github.com/thirschel/JellyBox/wiki/privacy): local processing, consented uploads, clipboard, and downloads.
- [File intake and browser requirements](https://github.com/thirschel/JellyBox/wiki/browser-files).
- [Image processing](https://github.com/thirschel/JellyBox/wiki/image-processing): formats, dimensions, metadata, and fidelity.
- [ZIP constraints](https://github.com/thirschel/JellyBox/wiki/zip-format): paths, supported formats, and extraction checks.
- [Native PDF processing](https://github.com/thirschel/JellyBox/wiki/native-pdf): consent, fidelity, resource limits, retention, and cleanup.

## Running and developing Jellybox

- [Docker deployment and Compose examples](https://github.com/thirschel/JellyBox/wiki/docker).
- [Container footprint](https://github.com/thirschel/JellyBox/wiki/container-footprint): image size, idle resource use, and how to repeat the measurements.
- [Source development](https://github.com/thirschel/JellyBox/wiki/development).
- [Native runtime versions and notices](https://github.com/thirschel/JellyBox/wiki/native-runtime).
- [Architecture and contributor reference](https://github.com/thirschel/JellyBox/wiki/architecture).
- [Design system](https://github.com/thirschel/JellyBox/wiki/design-system).

## Publishing to the wiki

After merging documentation changes to `master`, clone the wiki beside your repository and publish from the repository root. Use an SSH key with write access to JellyBox:

```powershell
git clone git@github.com:thirschel/JellyBox.wiki.git ..\JellyBox.wiki
npm run docs:wiki -- ..\JellyBox.wiki
git -C ..\JellyBox.wiki add --all
git -C ..\JellyBox.wiki commit -m "Sync documentation from docs"
git -C ..\JellyBox.wiki push
```

For an existing clone, run `git -C ..\JellyBox.wiki pull --ff-only` before generating pages. The command copies Markdown pages, rewrites documentation links for the wiki, and links source files and examples back to `master`. It does not push changes or remove retired wiki pages; remove those pages from the wiki clone before committing.
