# cursor-symlink-test

Throwaway test plugin. Tests whether Cursor's marketplace install pipeline preserves a relative symlink whose target is inside the plugin's own dir tree.

## Layout

- `skills/linked-skill` is a symlink → `../nested/deep/canonical-skill` (relative, target inside plugin root)
- `nested/deep/canonical-skill/SKILL.md` is the real skill content

After install, check that the canonical skill content is reachable through `skills/linked-skill/SKILL.md` in Cursor's plugin cache. If yes → symlink either preserved or dereferenced (both fine). If no → install pipeline strips internal symlinks (architecture must change).

Background: parallel test against Claude Code documented in [pape-superpowers/pape-docs/0003](https://github.com/CarterPape/pape-superpowers/blob/split-into-axis-plugins/pape-docs/0003%20stage-3-implementation.md), which found internal symlinks survive Claude install. This repo extends that test to Cursor.
