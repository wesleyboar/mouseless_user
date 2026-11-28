# Mouseless config

This repo is the shared Mouseless configuration for both macOS accounts on this
Mac. Mouseless reads the real file here through a symlink:

```text
~/Library/Application Support/Mouseless/configs/config.yaml
  -> /Users/Shared/_accessibility/mouseless_user/config.yaml
```

## Important settings

These bindings support the Talon/Joy-Con setup:

- Toggle free mode: Right Shift tap (Talon follows it)
- Move up/left/down/right: I/J/K/L (leaves arrows free for Control+arrows;
  Talon sends Joy-Con ABXY as these)
- Hold for speed decrease: A (Joy-Con R)
- Free-mode wheel up/down/left/right: Shift+I/J/K/L, plus F17/F18/F19/F20
  (right stick)
- `free_mode_auto_off_s: 0`

Escape: Talon's notes call for `exit free mode` to be unbound. The saved config
binds it to Escape, and Escape was confirmed working on 2026-11-27.

## Gotchas

- Restart Mouseless after hand-editing the file or after the other account saves;
  Mouseless does not live-reload the shared file.
- The last account to save wins. Two running copies do not merge changes.
- Keep `config.yaml` group-writable so both accounts can save it:
  `chmod g+w config.yaml`.
- The first UI save may normalize whole numbers as floats, creating a noisy diff.
- Do not commit `licenses/`, `logs/`, or `.DS_Store`.

The symlink behavior was tested successfully for both accounts on 2026-11-20.
