# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-09

### Features
- ⌘W on a session's last block leaves the session empty; ⌘W on an empty session ends it through Tern's own close, so the close confirmation and session locks still apply (2026-11-11)
- ⌘W closes an idle shell, a file, a browser and other blocks that cannot lose work without Tern's confirmation sheet; an agent that has not exited, a shell running a command and a block with unsaved edits still ask (2026-12-02)

### Changed
- the code type-checks cleanly with luau-lsp against Tern 0.9.44's API (README › Develop)

## [0.1.0] - 2026-11-07

### Features
- ⌘⇧1 … ⌘⇧9 show the Nth session in the vertical tab list's order; ⌘⇧W closes the current session
- each host's default session (palette "스페이스: 지금 스페이스를 이 기기의 기본으로 고정") stays first among that host's sessions and neither close ends it
- ctrl+alt+shift+R and ctrl+alt+shift+C (Karabiner's ⌘R and ⇧⌘C) rename the tab and open the block note in a terminal or agent block, and keep the key's own action in other views
