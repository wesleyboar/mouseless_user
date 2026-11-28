# Mouseless config

Human-oriented notes are in [README.md](README.md). This file is for AI editors
and automation.

## Source of truth

`config.yaml` is the shared source of truth. Do not create per-account copies or
commit Mouseless licenses or logs.

## Live path

Each account's Mouseless config path must be a symlink to the shared file:

```text
~/Library/Application Support/Mouseless/configs/config.yaml
  -> /Users/Shared/_accessibility/mouseless_user/config.yaml
```

Quit Mouseless before repairing or replacing the symlink. After a hand edit or
a save from the other account, restart Mouseless before checking the settings.

## Editing and verification

- Preserve the Talon/Joy-Con bindings documented in `README.md`.
- Review `git diff` after UI saves; the app writes in place, so the symlink
  should survive.
- The two accounts have no merge behavior: the last save wins.
- If permissions regress, restore group write access with `chmod g+w config.yaml`.
