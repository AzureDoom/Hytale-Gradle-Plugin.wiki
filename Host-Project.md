# Host Project

The workspace uses a **host project** to resolve:

- Hytale assets
- Server runtime configuration

You can explicitly configure it:

```gradle
hytaleWorkspace {
    hostProject = ':modA'
}
```

If not set, the first project (by path) is used.

If `hytaleHomeOverride` is needed for `runAllMods`, configure it on the selected host
project's `hytaleTools` block. The workspace plugin uses the host project's resolved
assets path for the shared server launch.

```gradle
project(':modA') {
    hytaleTools {
        hytaleHomeOverride = "/path/to/Hytale/install/release/package/game/latest/Assets.zip"
    }
}
```

---

---

[[Home]] | [[Task Reference|Task-Reference]] | [[Troubleshooting]]
