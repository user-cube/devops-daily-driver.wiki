# Manual steps

What the playbook can't automate, once per machine:

| Step | Why |
|---|---|
| `bw --regenerate-session-key` | the first Bitwarden login; the dotfiles `bw` wrapper saves the session |
| `--tags local-restore`, `--tags raycast-import`, `--tags permissions` | tagged `never`: they need apps the first run installs ([Installing](Installing)) |
| Raycast hotkey (Settings → General) | kept in an encrypted database ([Raycast](Raycast)) |
| Register the signing key on GitHub | account side, needs your session ([Commit signing](Commit-signing)) |
| Fill in `~/.gitconfig-work` | the dotfiles ship a redacted placeholder; the playbook never overwrites your value |
| Approve system extensions | the Logitech and similar installers need Privacy & Security approval |
| AeroSpace Accessibility permission | a macOS prompt only you can answer ([Privacy permissions](Privacy-permissions)) |
| Keep a single macOS Desktop | AeroSpace only manages the windows of the current Space |
| Firefox `full-screen-api.macos-native-full-screen = false` | `about:config`, per profile: fullscreen video then doesn't open its own Space |
| Log out once | "Displays have separate Spaces" takes effect after it ([macOS settings](macOS-settings)) |
