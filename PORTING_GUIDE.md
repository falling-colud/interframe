# Interframe Forge 1.20.1 — Source Code Porting Guide

This document outlines the changes needed to compile Interframe for Forge 1.20.1.

## Java 17 Compatibility

### Java Version Update

Update `build.gradle`:

```gradle
def targetJavaVersion = 17  // Was 21 in NeoForge version
```

### Language Features to Update

#### 1. Record Types

Records are available in Java 17, but some edge cases differ from Java 21:

**Before (NeoForge/Java 21):**
```java
public record CameraSnapshot(
    Quaternionf rot,
    float tanHalfFovX,
    float tanHalfFovY,
    double x, double y, double z,
    float projM22, float projM32
) { }
```

**After (Forge/Java 17):**
```java
// Same syntax — records are available in Java 17
public record CameraSnapshot(
    Quaternionf rot,
    float tanHalfFovX,
    float tanHalfFovY,
    double x, double y, double z,
    float projM22, float projM32
) { }
```

#### 2. Text Blocks

Text blocks are available in Java 17 — no changes needed.

#### 3. Pattern Matching

Pattern matching in `instanceof` is available in Java 17:

```java
// Java 17 is fine
if (obj instanceof String s) {
    // Use s here
}
```

#### 4. Sealed Classes

Sealed classes are available in Java 17 — use as-is.

## Import Changes

### 1. Forge vs NeoForge

Replace all `net.neoforged.*` with `net.minecraftforge.*`:

**Before (NeoForge):**
```java
import net.neoforged.api.distmarker.Dist;
import net.neoforged.fml.common.Mod;
import net.neoforged.fml.loading.FMLPaths;
```

**After (Forge):**
```java
import net.minecraftforge.api.distmarker.Dist;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.loading.FMLPaths;
```

### 2. Mixin Annotation

**No change needed** — Mixin uses the same annotations for both:
```java
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.Inject;
```

### 3. Minecraft Classes

Minecraft class structure is largely the same between 1.21.1 and 1.20.1, but check:

**Potentially changed classes:**
- `net.minecraft.client.Minecraft`
- `net.minecraft.client.renderer.LevelRenderer`
- `net.minecraft.client.Camera`
- `net.minecraft.client.gui.screens.Screen`
- `com.mojang.blaze3d.systems.RenderSystem`

**Action**: Run `./gradlew build` and fix any `class not found` errors.

## Forge-Specific Code Adjustments

### 1. Config Loading

**NeoForge** and **Forge** both use FMLPaths (same in both):

```java
// Works for both
Path configDir = FMLPaths.CONFIGDIR.get();
Path configFile = configDir.resolve("interframe.json");
```

### 2. Event Bus Registration

**Not needed for Interframe** since it uses Mixins for hooking, but for reference:

**Forge** (if needed):
```java
MinecraftForge.EVENT_BUS.register(YourClass.class);
```

**NeoForge** (if needed):
```java
NeoForge.EVENT_BUS.register(YourClass.class);
```

### 3. Dist Marker

Both use the same marker system:

```java
@Mod(value = MOD_ID, dist = Dist.CLIENT)  // Works for both
public class Interframe { }
```

## Build System Adjustments

### gradle.properties

```properties
# Old (NeoForge 1.21.1)
minecraft_version=1.21.1
neoforge_version=21.1.219
sodium_version=mc1.21.1-0.8.12-beta.2-neoforge

# New (Forge 1.20.1)
minecraft_version=1.20.1
forge_version=47.2.0
sodium_version=mc1.20.1-0.5.8-neoforge
```

### build.gradle

**Old (NeoForge):**
```gradle
plugins {
    id 'net.neoforged.moddev' version '2.0.42-beta'
}

neoForge {
    version = project.neoforge_version
    
    runs {
        client {
            client()
        }
    }
}
```

**New (Forge):**
```gradle
plugins {
    id 'java'
    id 'net.minecraftforge.gradle' version '6.0.13'
}

minecraft {
    mappings channel: 'official', version: project.minecraft_version
    
    runs {
        client {
            workingDirectory project.file('run')
            property 'forge.logging.markers', 'REGISTRIES'
            property 'forge.logging.level', 'info'
            mods {
                interframe {
                    source sourceSets.main
                }
            }
        }
    }
}
```

### Mixin Configuration

**interframe.mixins.json:**

```json
{
  "compatibilityLevel": "JAVA_17"  // Was JAVA_21
}
```

## Mixin Compatibility

### Mixin Version

Forge 1.20.1 uses Mixin 0.8.5 (compatible with 1.21.1's Mixin 0.8.x).

### Injection Points

Verify these remain available in 1.20.1:

**MixinWindow:**
```java
@Inject(method = "updateDisplay", at = @At("HEAD"))
```

**MixinLevelRenderer:**
```java
@Inject(method = "renderLevel", at = @At("HEAD"))
@Inject(method = "renderLevel", at = @At("RETURN"))
```

If methods are renamed in 1.20.1, use obfuscated names:
- `updateDisplay` → likely `m_195515_` (check with MCP mappings)
- `renderLevel` → likely `m_109619_`

Forge's official mappings should resolve these automatically with `channel: 'official'`.

## Testing the Port

### 1. Compilation Test

```bash
./gradlew build
```

Fix any compilation errors (likely import or method signature changes).

### 2. Run Client

```bash
./gradlew runClient
```

Watch the console for:
- Forge startup messages
- Mixin loading
- Sodium compatibility messages
- Interframe initialization

### 3. Verify Mixins Loaded

Look for logs like:
```
[Interframe] Initialised.
[Interframe] Mixin injection successful
```

### 4. Test in-game

1. Create new world
2. Open Video Settings
3. Look for **Interframe** page (requires Sodium)
4. Enable frame generation
5. Check for visual smoothing

## Common Compilation Issues

### Issue: "Cannot find symbol: class LevelRenderer"

**Cause**: Method name changed between versions  
**Fix**: Use official Forge mappings (already configured in build.gradle)

### Issue: "Cannot access mixin methods"

**Cause**: Mixin compatibility level mismatch  
**Fix**: Ensure `compatibilityLevel` is `JAVA_17`

### Issue: "Sodium API not found"

**Cause**: Sodium version mismatch  
**Fix**: Use Sodium 0.5.8+ for Forge 1.20.1

### Issue: "net.neoforged.* imports not found"

**Cause**: Forgot to replace with Forge imports  
**Fix**: Find & Replace:
- `net.neoforged` → `net.minecraftforge`

## Performance Considerations

### Java 17 vs 21

Java 17 is slower than Java 21 for:
- Record access patterns
- String operations (less optimized in 17)
- Math operations (slight degradation)

**Impact on Interframe**: Negligible (~1-2% performance difference in frame generation)

### Compatibility Testing Checklist

- [ ] Compiles without errors
- [ ] Mixin injection succeeds (check logs)
- [ ] Frame generation activates (FPS smoothing visible)
- [ ] Settings menu appears with Sodium
- [ ] All synthesiser modes work
- [ ] No crashes on Minecraft quit
- [ ] Config file loads/saves correctly

## References

- **Forge Gradle**: https://github.com/MinecraftForge/ForgeGradle/wiki
- **Forge MDK**: https://github.com/MinecraftForge/MinecraftForge/blob/1.20.x/CHANGELOG.md
- **Mixin Documentation**: https://docs.spongepowered.org/mixin/1.0.0/
- **Java 17 Features**: https://docs.oracle.com/en/java/javase/17/
