# deid

deid replaces the identifying information of a text with typed placeholders on your computer and puts the original
information back into the answer of the LLM you use. The text you paste, dictate or drop stays on your computer.

The packages below do not include the detection model. The application downloads the model of a domain from
the Hugging Face Hub when you install the domain; only model files are downloaded, and no text is sent.

## System requirements

| System | Package |
|---|---|
| macOS on Apple Silicon | `deid-macos-arm64.dmg` |
| Windows, 64-bit | `deid-windows-x64.msi` |
| Linux, x86_64 | `deid-linux-x86_64.AppImage` |

## Updates

The application checks `latest.json` of the latest release at start. It downloads a newer version, checks its
signature and installs it when the application exits.

## Licence

- [End-user licence (EULA)](https://github.com/roselabs-io/deid-releases/releases/latest/download/EULA.md)
- [Third-party notices](https://github.com/roselabs-io/deid-releases/releases/latest/download/THIRD_PARTY_NOTICES.md)
