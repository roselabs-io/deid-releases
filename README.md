# deid

deid replaces the identifying information of a text with typed placeholders on your computer and puts the original
information back into the answer of the LLM you use. The text you paste, dictate or drop stays on your computer.

The packages below do not include the detection model. The application downloads one model, used for every domain,
from the Hugging Face Hub; only model files are downloaded, and no text is sent.

## System requirements

| System | Package |
|---|---|
| macOS on Apple Silicon | `deid-macos-arm64.dmg` |
| Windows, 64-bit | `deid-windows-x64.msi` |
| Linux, x86_64 | `deid-linux-x86_64.AppImage` |

## First launch

The first launch shows a setup screen. It downloads the detection model (required) and, if chosen, the dictation model
(486 MB), with progress; "Quit" closes the window. A last optional step opens the Claude Desktop extension, or is skipped; it can also be done from the account menu. A dictation model not chosen there is downloaded from the Text step,
at the first use of Dicter. Both are stored in the data directory below.

## Connect to Claude

deid has an MCP server, `deid-mcp`, installed with the application. It runs on your computer. It gives Claude the
de-identified text of a file (`redact_file`) or of the document open in deid (`current_document`), and writes or shows
Claude's answer with the original information on your computer (`reidentify_to_file`, `reidentify_to_app`). The
application must be installed. Showing an answer in the window and reading the open document need deid to be open.

| Client | Steps |
|---|---|
| Claude Desktop (macOS, Windows) | in deid, Settings › "Connect to Claude" › "Connect to Claude Desktop": deid opens its bundled extension with Claude Desktop, which asks you to confirm. If Claude Desktop is not installed, the dialog says so and offers Claude's download page. If Deid is not installed in its usual location, set "Location of Deid" in the extension's settings to the file named `deid-mcp` in the `deid-backend` folder inside the installed application |
| Claude Code (macOS), under "Advanced" in the dialog | in Claude Code run `/plugin marketplace add /Applications/Deid.app/Contents/Resources/deid-backend/claude-plugin` and `/plugin install deid@deid` |
| Another client that starts local MCP servers over standard input and output | set its command to the `deid-mcp` executable. macOS: `/Applications/Deid.app/Contents/Resources/deid-backend/deid-mcp`. Codex CLI, in `~/.codex/config.toml`: `[mcp_servers.deid]` and `command = "/Applications/Deid.app/Contents/Resources/deid-backend/deid-mcp"` |

`reidentify_to_file` writes into the output folder set in Settings, "Output folder for restored files"; without one it refuses, and it does not overwrite a file. Settings has "Connect to Claude", which shows the same
steps. `deid.mcpb` and `deid-claude-plugin.zip` are also release files, for a client that cannot reach the application's copy. `DEID_MCP_READ_ONLY=1` in the client's environment for the
server removes the two tools that write an answer.

The extension and the plugin were not tested with every client version, and the Linux AppImage is not covered. Claude
reads the de-identified text only, but the client can also read other files on your computer; keep identifiable files
out of its reach. The text of a file the server de-identifies (`redact_file`) is not reviewed in the window, and
detection can miss information.

## Data stored on your computer

deid stores the following; deleting the application does not delete it. In the application, Settings has "Remove all
deid data", which deletes the models, the sessions, their key and the window's storage, and "Remove models only".

| What | macOS | Windows | Linux |
|---|---|---|---|
| Models, sessions | `~/Library/Application Support/io.roselabs.deid/` | `%APPDATA%\io.roselabs.deid\` | `~/.local/share/io.roselabs.deid/` |
| Window storage and caches | `~/Library/WebKit/io.roselabs.deid/`, `~/Library/Caches/io.roselabs.deid/` | `%LOCALAPPDATA%\io.roselabs.deid\` | `~/.local/share/io.roselabs.deid/`, `~/.cache/io.roselabs.deid/` |
| Key of the sessions | Keychain: service `io.roselabs.deid`, account `sessions-key-2`; an item with the account `sessions-key` is the earlier build's, which the application copies into its own item and deletes | Credential Manager: `sessions-key@io.roselabs.deid` | Secret Service: service `io.roselabs.deid`, user `sessions-key` |

On Windows, uninstalling deid asks whether to remove the models, the sessions and their key of the user who
uninstalls; a silent uninstall removes them only with `msiexec /x deid-windows-x64.msi DEIDREMOVEDATA=1 /qn`. The
window's folder in `%LOCALAPPDATA%` stays.

The macOS paths and Keychain entry were read on a Mac; the Windows and Linux entries are the default locations of the
tools deid uses and were not checked on those systems.

## Updates

The application checks `latest.json` of the latest release at start. It downloads a newer version, checks its
signature and installs it when the application exits.

## Licence

- [End-user licence (EULA)](https://github.com/roselabs-io/deid-releases/releases/latest/download/EULA.md)
- [Third-party notices](https://github.com/roselabs-io/deid-releases/releases/latest/download/THIRD_PARTY_NOTICES.md)
