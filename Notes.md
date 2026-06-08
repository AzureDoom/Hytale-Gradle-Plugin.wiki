# Notes

- All mod projects must resolve to the same `hytaleVersion` and `patchline`
  (after applying workspace defaults and/or local overrides)
- `runAllMods` fails early if versions mismatch
- Asset packs are staged into `run/mods/`
- Symlinks are used when possible, with copy fallback
- `common` should not apply the plugin unless it is a real mod

---

---

[[Home]] | [[Task Reference|Task-Reference]] | [[Troubleshooting]]
