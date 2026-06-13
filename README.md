# SSH Plus Remote

> A commercial-grade SSH, SFTP, terminal, tunneling, and remote operations workspace for JetBrains IDEs.

SSH Plus Remote brings daily SSH workflows directly into IntelliJ IDEA and other JetBrains IDEs. It helps developers and operations teams manage saved hosts, open interactive SSH terminals, browse and edit remote files, transfer files, create local tunnels, inspect logs, and generate redacted diagnostics without constantly switching between separate tools.

The plugin is designed for professional remote development and production-aware operations, with host key verification, JetBrains PasswordSafe integration, production confirmations, and privacy-first diagnostics built into the workflow.

## Highlights

- **Native JetBrains workflow**: A dedicated `SSH Plus` Tool Window with connections, terminals, files, transfers, tunnels, logs, and diagnostics in one place.
- **Interactive SSH terminal**: Uses the IDE's bundled JediTerm terminal component for ANSI/256-color rendering, cursor support, shell history, full-screen TUI apps, and native copy/paste behavior.
- **Connection manager**: Create, edit, duplicate, rename, delete, search, group, tag, and quickly activate saved SSH connections.
- **Quick Connect**: Press `Ctrl+Shift+S` to search saved hosts and open a terminal directly.
- **OpenSSH-friendly**: Import `~/.ssh/config` and export readable OpenSSH config files with SSH Plus metadata preserved as comments.
- **Remote file workspace**: Browse remote directories, open text files, save changes atomically, rename files, create folders, download files, and delete remote paths.
- **Drag-and-drop upload**: Drop local files or folders onto the remote file tree, with conflict prompts and progress feedback.
- **Local port forwarding**: Create and stop local tunnels from inside the IDE.
- **Command and log helpers**: Run short remote commands and inspect `tail -n` output from dedicated tabs.
- **Security-first defaults**: Passwords and key passphrases are stored only in JetBrains PasswordSafe; changed host keys are blocked; diagnostics are redacted by default.

## Current Status

SSH Plus Remote is being prepared for paid publication on JetBrains Marketplace.

- Plugin name: **SSH Plus Remote**
- Plugin ID: `com.sshplus.remote`
- Pricing model: Paid plugin
- Marketplace URL: Coming soon
- Vendor: SSH Plus

Before the public Marketplace release, the final product page, screenshots, product code, EULA, privacy policy, support URL, signing certificate, and license flow should be finalized.

## Screenshots

Recommended screenshots for the public repository and Marketplace listing:

- `docs/assets/tool-window.png` - Main SSH Plus Tool Window
- `docs/assets/terminal.png` - Interactive SSH terminal
- `docs/assets/files.png` - Remote file tree and editor
- `docs/assets/tunnels.png` - Local tunnel management
- `docs/assets/known-hosts.png` - Known hosts management

## Compatibility

- JetBrains IDE baseline: 2023.2+ (`sinceBuild=232`)
- Build target: IntelliJ IDEA Community 2023.2.6
- Runtime: Java 17
- Language: Kotlin
- Main SSH runtime dependency: `com.github.mwiede:jsch`
- Terminal dependency: JetBrains bundled Terminal plugin

## Installation

### JetBrains Marketplace

Once published, SSH Plus Remote can be installed from JetBrains Marketplace or directly from the IDE:

1. Open **Settings / Preferences**.
2. Go to **Plugins**.
3. Search for **SSH Plus Remote**.
4. Install the plugin and restart the IDE if prompted.
5. Activate the paid license through the JetBrains Marketplace flow.

### Manual Development Build

For local development or internal testing, build the plugin ZIP:

```powershell
.\gradlew.bat buildPlugin
```

Then install the generated ZIP through:

```text
Settings / Preferences -> Plugins -> Install Plugin from Disk...
```

## Quick Start

1. Open the **SSH Plus** Tool Window from the right side of the IDE.
2. Click **New Connection** to create a host, or click **Import** to import an OpenSSH config.
3. Select a connection and click **Connect** to open an interactive SSH terminal.
4. Use the **Files** tab to browse remote directories after a terminal session is connected.
5. Use the **Transfer** tab for upload/download operations.
6. Use the **Tunnels** tab to create local port forwarding rules.
7. Use the **Logs** tab for quick remote log inspection.
8. Use `Ctrl+Shift+S` for fast host search and direct connection.

## Features

### Connection Management

- Saved SSH connection profiles
- Connection groups
- Search and quick activation
- Duplicate, rename, move, and delete actions
- Tags and default remote path metadata
- Environment markers such as development and production
- Production operation confirmation
- Connection status indicators
- Keep-alive and connection timeout settings

### Authentication

Supported connection modes:

- Password
- Key pair
- OpenSSH config oriented connection
- SSH agent oriented connection

Secrets are stored through JetBrains PasswordSafe. Passwords and private key passphrases are not written to exported OpenSSH config files.

### Terminal

- Multi-tab interactive SSH terminals
- JediTerm-based rendering
- `xterm-256color` PTY
- ANSI colors and cursor support
- Shell history and normal line editing
- Native terminal copy/paste behavior
- Support for common full-screen TUI applications such as `vim`, `top`, and `htop`
- Connection status updates when sessions connect or disconnect
- Background cleanup of sessions when tabs, tool windows, or projects close

### Remote Files

- Lazy-loading remote file tree
- Remote directory refresh and parent navigation
- New remote folder creation
- Remote rename with toolbar action and `F2`
- Recursive remote delete with confirmation
- Remote file download
- Text file open and edit
- Atomic save using temporary upload and rename
- Remote conflict detection before saving
- Binary file protection
- Large file edit protection for files over 1 MB

### Transfers

- Single-file upload and download
- Drag-and-drop file upload
- Recursive folder upload
- Upload conflict prompts
- Progress feedback
- Batched SFTP session reuse for bulk uploads
- Symlinked directory skip protection during recursive upload

### Tunnels

- Local port forwarding
- Local and remote port validation
- Start/stop tunnel workflow
- Background tunnel cleanup on dispose

### Commands, Logs, and Diagnostics

- Short remote command execution
- Command timeout protection
- Remote `tail -n` helper
- Redacted diagnostics preview
- IDE build, OS, Java, connection count, selected connection, and tunnel state summary
- Hostnames, IPs, user paths, and private key paths are masked in diagnostics

## Security and Privacy

SSH Plus Remote is built around conservative remote-operation defaults:

- Host key verification is required.
- Unknown host keys require explicit SHA256 fingerprint confirmation.
- Changed host keys are blocked instead of being allowed once.
- Known host records are persisted by the plugin and can be managed from Settings.
- Passwords and private key passphrases are stored in JetBrains PasswordSafe.
- Diagnostics are generated locally and redacted by default.
- The plugin does not need to collect or upload remote host information for normal operation.

## OpenSSH Import and Export

SSH Plus Remote can import common OpenSSH host entries:

```sshconfig
Host prod-api
  HostName 10.0.0.12
  User deploy
  Port 22
  IdentityFile ~/.ssh/id_ed25519
  ServerAliveInterval 30
```

Exports are readable OpenSSH config files. SSH Plus metadata such as display name, group, tags, environment, and default remote path is preserved in comments so the file can be imported back into SSH Plus later.

Passwords and passphrases are never exported into OpenSSH config files.

## Encrypted Backup

SSH Plus Remote supports encrypted backup import/export for SSH Plus connection data.

The backup format can include:

- Connections
- Groups
- Saved password references
- Saved private key passphrase references

Backups are encrypted with a password-derived AES/GCM key and require the backup password during restore.

## Build From Source

Run tests:

```powershell
.\gradlew.bat test
```

Run the core self-test helper:

```powershell
.\scripts\core-self-test.ps1
```

Build the plugin:

```powershell
.\gradlew.bat buildPlugin
```

Run a development IDE:

```powershell
.\gradlew.bat runIde
```

Recommended local setup:

- Java 17
- Gradle Wrapper
- IntelliJ IDEA 2023.2+ for compatibility testing
- Do not keep a Marketplace `product-descriptor` in local `runIde` builds unless testing the paid-license flow intentionally.

## Marketplace Release Checklist

Before publishing the paid plugin, verify:

- Final brand name, plugin ID, vendor name, and icons
- Marketplace paid product code
- EULA URL
- Privacy Policy URL
- Support URL
- Documentation URL
- Plugin signing certificate
- Marketplace publish token
- `buildPlugin` output
- Plugin Verifier result
- Manual testing on supported JetBrains IDE versions
- Screenshots and Marketplace description
- Changelog and release notes
- Paid license behavior in the Marketplace sandbox

## Roadmap

- Final JetBrains Marketplace paid-license integration
- Richer transfer queue with retry and pause controls
- More advanced remote file editor workflows
- More granular production safety policies
- Broader JetBrains IDE compatibility validation
- Additional documentation and screenshots

## Support

- GitHub Issues: use this repository to report bugs, feature requests, and reproducible problems.
- Diagnostics: use the built-in redacted diagnostics preview when sharing environment details.
- Email: `1143543316@qq.com`

## License

SSH Plus Remote is commercial software.

Unless a separate written license says otherwise, all source code, icons, documentation, product names, and brand assets in this repository are provided with all rights reserved. Purchasing the JetBrains Marketplace version grants use of the plugin under the Marketplace and product license terms. It does not grant permission to redistribute, resell, or repackage the source code or product assets.
