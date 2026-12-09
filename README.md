# Herdr Keys for Tern

A [Tern](https://stencil.so/tern) plugin that brings [herdr](https://github.com/herdrdev/herdr)-style spaces
to Tern. A herdr space is a Tern session.

| Key | Effect |
| --- | --- |
| ⌘⇧1 … ⌘⇧9 | Show the Nth session in the vertical tab list's order (hosts in host order) |
| ⌘W | Close the focused block. Only an agent (omp and the like, even idle), a shell running a command or a block with unsaved edits goes through Tern's close confirmation; an idle shell, a file, a browser and other blocks close at once. A session's last block leaves it empty; ⌘W on an empty session ends it through Tern's own command, so the close confirmation and locks still apply |
| ⌘⇧W | Close the current session, never a host's default |
| ctrl+alt+shift+R | Rename the tab in a terminal or agent block; in other views, run that view's ⌘R action (a browser reloads) |
| ctrl+alt+shift+C | Open the block note in a terminal or agent block; in other views, run that view's ⇧⌘C action |

An empty session stays open on ⌘W when it has parked blocks, when it is the host's only session, or when it is the
host's default.

**Default spaces:** the palette command "스페이스: 지금 스페이스를 이 기기의 기본으로 고정" pins the current session as
its host's default. A default stays first among that host's sessions and neither close ends it. The pin keeps the
session's id, so renaming the session keeps it pinned.

## Setup

```sh
tern plugin install github.com/nahwan-kim/tern-herdr-keys
# or, from a clone: tern plugin link .
```

- **⌘N:** plugin keys cannot take this Tern default, so map it in `settings.json`:
  `"keybinds": { "cmd+n": "new_session" }`.
- **Empty sessions:** since Tern 0.9.41 a session closes with its last tab unless `settings.json` has
  `"close_empty_sessions": false` (Settings › Closing). Without it the first ⌘W on a session's last block ends the
  session, so the empty-session step above never happens.
- **⌘R and ⇧⌘C:** Tern's text input takes these before its keymap. A Karabiner rule active while Tern is frontmost
  sends them as ctrl+alt+shift+R / ctrl+alt+shift+C.

## Develop

```sh
tern plugin types . && luau-lsp analyze --definitions=tern.d.luau --platform=standard window.luau
```

`tern plugin types .` writes `tern.d.luau` (ignored by git) for the installed Tern's API.

## License

MIT
