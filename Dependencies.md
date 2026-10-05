# Dependencies

When pulling in other mods/plugins, prefer the Hytale-specific configurations over plain `compileOnly`/`implementation`.

| Configuration          | Compile classpath     | Local runs                                             | Decompiled for IDE                    |
|------------------------|-----------------------|--------------------------------------------------------|---------------------------------------|
| `vineImplementation`   | ✅ (`implementation`) | Plugin jars → `run/mods`; libraries → server classpath | ✅                                    |
| `vineCompileOnly`      | ✅ (`compileOnly`)    | ❌                                                     | ✅                                    |
| `vineDecompileTargets` | ❌                    | ❌                                                     | ✅                                    |
| `vineMod`              | ❌                    | Copied into `run/mods`                                 | ❌                                    |
| `requiredDependency`   | ✅ (`implementation`) | Normal runtime classpath                               | ❌ (used as decompile classpath only) |
| `optionalDependency`   | ✅ (`compileOnly`)    | ❌                                                     | ❌ (used as decompile classpath only) |

None of these bundle the dependency into your mod jar.

```gradle
dependencies {
    // Compile against it AND have it present when running the server locally
    vineImplementation 'com.example:some-runtime-mod:1.0.0'

    // Compile against it, but don't stage it into local runs
    vineCompileOnly 'curse.maven:hexcodes-1448311:8166165'

    // Only want decompiled sources in the IDE for something you don't otherwise declare
    vineDecompileTargets 'com.example:reference-lib:2.3.0'

    // Just drop another mod into run/mods for testing — no compile access
    vineMod 'com.example:companion-mod:1.0.0'

    // Modtale: modtale:<Alias>_<ProjectID>:<Version>
    // Alias is just a readable label (e.g. `LevelingCore`) and must not contain `_`.
    // ProjectID is shown on the right side of the project page.
    // Version can be found from the Changelog button.
    vineImplementation 'modtale:LevelingCore_ProjectID:Version'

    // Modifold: modifold:<Alias>_<projectSlug>:<versionID>
    // Alias rules are the same as Modtale.
    // Both values come from a link like: https://modifold.com/mod/projectSlug/version/versionID
    vineImplementation 'modifold:LevelingCore_projectSlug:versionID'
}
```

## Why the `vine*` configurations?

Dependencies declared in `vineImplementation`, `vineCompileOnly`, and `vineDecompileTargets` are decompiled with Vineflower. Their sources are attached in your IDE automatically. Plain `compileOnly`/`implementation` dependencies don't get this.

Things to know:

* Dependencies in these three configurations must use full `group:name:version` coordinates, or the build fails.
* Declaring the same coordinate in more than one of them is harmless, because it's only decompiled once.

## Alias Format (Modtale / Modifold)

The plugin splits the module name on the **first** underscore. Everything before it is the alias, and everything after it is the real project ID/slug.

* The alias must not contain `_`.
* The project ID/slug may contain `_`.
* The alias is optional, but without one, an ID containing `_` would be split incorrectly. Always using an alias is the safe choice.

Modtale dependencies are resolved through the Modtale API during configuration and cached in `build/modtale-maven-cache/`.

## Repositories

CurseMaven, Modtale, Modifold, and several Hytale community Maven repos are added automatically. See [[Repositories]] for the full list and how to disable individual repos.

---

[[Home]] | [[Task Reference|Task-Reference]] | [[Troubleshooting]]