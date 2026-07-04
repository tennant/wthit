# WTHIT Minecraft 26.2 port (community patch)

Unofficial port from **26.1.1** → **26.2**, tested with:

- Fabric Loader 0.19.3 + Fabric API 0.154.0+26.2
- NeoForge 26.2.0.7-beta
- Forge 26.2-65.0.3
- badpackets 0.12.2 

Base commit: `8a61749b` (`dev/master` as of port date)

## Apply the patch

From a clean checkout of `dev/master`:

```bash
git apply wthit-26.2-port.patch
```

## What changed (summary)

- Toolchain: MC 26.2, Loom 1.17.13, Gradle 9.5.1, foojay-resolver 1.0.0
- 26.2 GUI API: `Minecraft.screen` / `setScreen` → `gui.screen()` / `gui.setScreen()`; HUD helpers on `gui.hud`
- Tab bar: `MenuTabBar` + `Tab.getLayout()`
- `I18n.exists` → `Language.getInstance().has()`
- Registry constants: `EntityTypes`, `BlockEntityTypes`, `Blocks.WOOL.black()`, advancement predicates package move
- Forge: `IForgeShearable` removed → use WTHIT's `IShearable` mixin marker
- Metadata + CHANGELOG header for `20.x / 26.2`
- Test plugin blacklist uses `BlockEntityTypes.BANNER` instead of `BED` (bed block entity removed in 26.2).
