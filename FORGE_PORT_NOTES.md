# Interframe Forge 1.20.1 Port — Migration Notes

This document describes the changes made to port Interframe from NeoForge 1.21.1 to Forge 1.20.1.

## Build System Changes

### Gradle Plugin

**Before (NeoForge):**
```gradle
plugins {
    id 'net.neoforged.moddev' version '2.0.42-beta'
}
```

**After (Forge):**
```gradle
plugins {
    id 'net.minecraftforge.gradle' version '6.0.13'
}
```

### Minecraft & Loader Configuration

**Before (NeoForge):**
```properties
minecraft_version=1.21.1
neoforge_version=21.1.219
```

**After (Forge):**
```properties
minecraft_version=1.20.1
forge_version=47.2.0
```

### Java Version

**Before:** Java 21 required  
**After:** Java 17 required (Forge 1.20.1 standard)

## Dependency Changes

### Sodium

**Before (NeoForge):**
```properties
sodium_version=mc1.21.1-0.8.12-beta.2-neoforge
```

**After (Forge):**
```properties
sodium_version=mc1.20.1-0.5.8-neoforge
```

Note: Sodium 0.5.8 for Forge/NeoForge is used instead of 0.8.x (which is NeoForge-only on 1.21.1).

### ONNX Runtime

**No change:** Version 1.18.0 remains the same. It's an optional compile-only dependency.

## Mod Descriptor Changes

### File Rename

**Before:** `src/main/resources/META-INF/neoforge.mods.toml`  
**After:** `src/main/resources/META-INF/mods.toml`

### Configuration Content

**Before (NeoForge):**
```toml
modLoader="javafml"
loaderVersion="[4,)"

[[dependencies.interframe]]
modId="neoforge"
type="required"
versionRange="[21.1,)"

[[dependencies.interframe]]
modId="minecraft"
type="required"
versionRange="[1.21.1,1.22)"

[[dependencies.interframe]]
modId="sodium"
type="optional"
versionRange="[0.8,)"
```

**After (Forge):**
```toml
modLoader="javafml"
loaderVersion="[43,)"  # Forge uses different loader versions

[[dependencies.interframe]]
modId="forge"
type="required"
versionRange="[47,)"  # Forge instead of NeoForge

[[dependencies.interframe]]
modId="minecraft"
type="required"
versionRange="[1.20.1,1.21)"  # Updated version range

[[dependencies.interframe]]
modId="sodium"
type="optional"
versionRange="[0.5.8,)"  # Older Sodium version for 1.20.1
```

## Mixin Configuration Changes

### Java Compatibility Level

**Before:**
```json
"compatibilityLevel": "JAVA_21"
```

**After:**
```json
"compatibilityLevel": "JAVA_17"
```

## Source Code Changes

### Import Changes

**NeoForge imports:**
```java
import net.neoforged.api.distmarker.Dist;
import net.neoforged.fml.common.Mod;
import net.neoforged.fml.loading.FMLPaths;
```

**Forge equivalents:**
```java
import net.minecraftforge.api.distmarker.Dist;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.loading.FMLPaths;  // Same path in Forge
```

### Config Path Changes

In `InterframeConfig.java`, the config path uses Forge's FML paths (same as NeoForge in 1.20+):

```java
// Both use this (they're compatible)
Path configPath = FMLPaths.CONFIGDIR.get().resolve("interframe.json");
```

## Testing Recommendations

1. **Test with Sodium 0.5.8** to verify config page registration
2. **Test with Iris** (if available for 1.20.1) to verify capture behavior
3. **Verify Mixin injection** by checking logs for:
   - `MixinWindow` injection into swap buffer hook
   - `MixinLevelRenderer` injection for camera/depth capture
4. **Test frame generation** at multiple settings (2x, 3x, 4x)
5. **Test all synthesiser modes**: Blend, Reproject, Timewarp, Neural (if ONNX available)

## Known Issues & Workarounds

### Issue: Sodium version incompatibility

**Workaround:** Ensure you're using Sodium 0.5.8+ for Forge (not the NeoForge-specific 0.8.x).

### Issue: ONNX Runtime not found

**Workaround:** This is expected if you don't provide the runtime. The mod gracefully falls back to
the built-in synthesisers (Blend, Reproject, Timewarp).

### Issue: Mixin debug logging

**To enable:** Add `System.setProperty("mixin.debug", "true");` or use the `-Dmixin.debug` JVM flag.

## Future Compatibility

When porting to newer Forge versions:

1. Check Forge loader version requirements in the version release notes
2. Update `loaderVersion` in `mods.toml` accordingly
3. Verify Sodium availability and update version range
4. Test Java compatibility level (may change if Forge raises minimum Java version)
5. Re-verify Mixin compatibility with newer Mixin library versions

## References

- **Forge Gradle Documentation**: https://github.com/MinecraftForge/ForgeGradle/blob/1.20.x/README.md
- **Forge MDK**: https://files.minecraftforge.net/
- **Sodium Forge**: https://modrinth.com/mod/sodium
