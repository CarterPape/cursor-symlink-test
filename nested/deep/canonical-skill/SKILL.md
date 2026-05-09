---
name: canonical-skill
description: Real skill living at nested/deep/. The skills/linked-skill symlink at the plugin root should resolve here.
---

# Canonical skill

This is the real SKILL.md.

If a tool reads it via `skills/linked-skill/SKILL.md` after installing this plugin, the install pipeline preserved the symlink (or dereferenced it during copy — both outcomes are acceptable).

If `skills/linked-skill/` doesn't exist after install, or exists but is empty, the install pipeline stripped the symlink and the inverted-symlink layout is unsafe to ship.
