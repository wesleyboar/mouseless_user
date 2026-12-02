# Mouseless config

This repo is the shared Mouseless configuration for both macOS accounts on this
Mac. Mouseless reads the real file here through a symlink:

```text
~/Library/Application Support/Mouseless/configs/config.yaml
  -> /Users/Shared/_accessibility/mouseless_user/config.yaml
```

## Where the bindings are

Key bindings and behavior settings live only in `config.yaml`. Do not copy
them into docs; a copy goes stale and misleads. For a picture of the current
bindings see `../layer-map-mouseless-free.svg` and
`../layer-map-mouseless-grid.svg`, and update those when `config.yaml` changes.

## Talon/Joy-Con dependencies

Talon follows Mouseless's free mode and sends Joy-Con buttons as Mouseless keys.
The exact bindings Talon relies on are listed in
`talon_user/personal/joycon/BUTTON_MAP.md`. If you change the free-mode toggle,
movement, speed, wheel, or exit bindings, or `free_mode_auto_off_s`, check that
file and `config.yaml` still agree.

## Gotchas

- Restart Mouseless after hand-editing the file or after the other account saves;
  Mouseless does not live-reload the shared file.
- The last account to save wins. Two running copies do not merge changes.
- Keep `config.yaml` group-writable so both accounts can save it:
  `chmod g+w config.yaml`.
- The first UI save may normalize whole numbers as floats, creating a noisy diff.
- Do not commit `licenses/`, `logs/`, or `.DS_Store`.

The symlink behavior was tested successfully for both accounts on 2026-11-20.
