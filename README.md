# Herdr Keys for Tern

Use [Tern](https://stencil.so/tern) sessions like [herdr](https://github.com/herdrdev/herdr) spaces. Switch sessions by number, close one block at a time and pin a default session for each host.

<img src="images/sessions.png" width="234" alt="Three Tern sessions in order: Studio, Writing and Sandbox">

Here, `⌘⇧2` selects **Writing**, not the second tab in Studio. Tern's own `⌘1` tab hints are separate.

## Install

```sh
tern plugin install github.com/nahwan-kim/tern-herdr-keys
```

If you already cloned the repository, run `tern plugin link .` from its root **instead**.

## First use

1. Open two sessions. Use `⌘⇧1` and `⌘⇧2` to switch between them. No remapping is needed.
2. To keep a session first on its host, select it and run `스페이스: 지금 스페이스를 이 기기의 기본으로 고정` from the command palette. The pin follows the session ID, so renaming it is safe.

## Shortcuts

| Keys | Action |
| --- | --- |
| `⌘⇧1` … `⌘⇧9` | Select the Nth session in sidebar order, counting across hosts. |
| `⌘W` | Close the focused block. Agents (even idle), running commands and unsaved edits go through Tern's confirmation. Idle shells and unmodified files close immediately. |
| `⌘⇧W` | Close the current session, except a host's pinned default. |
| `⌃⌥⇧R` | Rename a terminal or agent tab. In a browser, reload the page. |
| `⌃⌥⇧C` | Open the block note in a terminal or agent block. |

## Keep the last block and session separate

Since Tern 0.9.41, closing the last tab can close the session immediately. To leave the session open after the last block closes, turn off **Close empty sessions** in Settings → Closing. Alternatively, merge the settings below into `settings.json`. The optional `cmd+n` binding creates a new session; the plugin cannot override that default on its own.

```json
{
  "close_empty_sessions": false,
  "keybinds": { "cmd+n": "new_session" }
}
```

With that setting, pressing `⌘W` again on an empty session uses Tern's normal close command, including locks and confirmations. It leaves the session open if there are parked blocks, it is the host's only session, or it is the pinned default. Pinning protects the session, **not individual blocks**.

## Optional: shorter keys with Karabiner-Elements

Tern's text input receives `⌘R` and `⇧⌘C` before the keymap does. These optional mappings forward them to the plugin only while Tern is frontmost. Supported editor and database views keep their own actions for the original keys.

| Press | Forward to | In a terminal or agent |
| --- | --- | --- |
| `⌘R` | `⌃⌥⇧R` | Rename the tab. |
| `⇧⌘C` | `⌃⌥⇧C` | Open the block note. |

<details>
<summary>Karabiner-Elements rule for macOS</summary>

In **Complex Modifications → Add your own rule**, paste this single rule and save it. Skip this if you prefer the direct shortcuts.

```json
{
  "description": "Tern: rename tab and open block note",
  "manipulators": [
    {
      "type": "basic",
      "from": {
        "key_code": "r",
        "modifiers": {
          "mandatory": [
            "command"
          ]
        }
      },
      "to": [
        {
          "key_code": "r",
          "modifiers": [
            "left_control",
            "left_option",
            "left_shift"
          ]
        }
      ],
      "conditions": [
        {
          "type": "frontmost_application_if",
          "bundle_identifiers": [
            "^so\\.stencil\\.tern$"
          ]
        }
      ]
    },
    {
      "type": "basic",
      "from": {
        "key_code": "c",
        "modifiers": {
          "mandatory": [
            "command",
            "shift"
          ]
        }
      },
      "to": [
        {
          "key_code": "c",
          "modifiers": [
            "left_control",
            "left_option",
            "left_shift"
          ]
        }
      ],
      "conditions": [
        {
          "type": "frontmost_application_if",
          "bundle_identifiers": [
            "^so\\.stencil\\.tern$"
          ]
        }
      ]
    }
  ]
}
```

</details>

## Development

**Type-checking on Tern 0.9.56:** `tern plugin types .` can emit two definitions of `PaneEvent`. If `luau-lsp` reports a redefinition followed by unknown globals, check with `grep -n '^export type PaneEvent' tern.d.luau`. Use a compatible, previously generated definition file or regenerate it with a Tern build that fixes the duplicate. This affects static analysis, not plugin installation.

```sh
tern plugin types . && luau-lsp analyze --definitions=tern.d.luau --platform=standard window.luau
```

`tern plugin types .` writes `tern.d.luau` (gitignored) for your installed Tern API.

## License

[MIT](LICENSE)
