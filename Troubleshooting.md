# Troubleshooting

## A cask fails asking for a password

Casks with their own installers (Logitech) need the sudo password the playbook asks for at the start. Run again and give it, or `--tags <cask>` with it.

## `--check` fails installing from a tap

A tap isn't added in check mode, so a package from it can't be found. Run `--tags taps` for real first (CI does).

## The SketchyBar Slack / Discord badges turned grey

`brew upgrade sketchybar` changed the Cellar path and the Accessibility grant is lost: remove the old entry in Privacy & Security and run `--tags permissions` ([Privacy permissions](Privacy-permissions)).

## `ansible-galaxy` answers 500

Galaxy is down now and then: `scripts/install-collections.sh` installs the same versions from GitHub.

## Raycast import: no Bitwarden session

Run `bw --regenerate-session-key` once (the dotfiles `bw` wrapper), then `--tags raycast-import` with the sudo password ([Raycast](Raycast)).

## The dotfiles

Errors from `dotfiles-sync`, the git hooks or kube-guard: the [dotfiles' Troubleshooting](https://github.com/user-cube/dotfiles/wiki/Troubleshooting).
