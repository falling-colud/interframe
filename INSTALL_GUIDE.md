# Interframe Forge 1.20.1 — Installation & Setup Guide

## System Requirements

- **Java**: 17 or later (Forge 1.20.1 requires JDK 17+)
- **Minecraft**: 1.20.1
- **Forge**: 47.2.0 or later
- **GPU**: OpenGL 3.2+ capable (for GL functions)
- **RAM**: 2GB minimum (4GB+ recommended)

## Installation Steps

### 1. Install Forge 1.20.1

1. Download the **Forge 1.20.1 Installer** from [files.minecraftforge.net](https://files.minecraftforge.net/)
2. Run the installer and select "Install client"
3. Select your `.minecraft` directory
4. Click "Install"
5. Launch Minecraft with the newly created "Forge" profile

### 2. Install Interframe

1. Download the latest `interframe-<version>.jar` from the [Releases](../../releases) page
2. Locate your Minecraft mods folder:
   - **Windows**: `%APPDATA%\.minecraft\mods`
   - **macOS**: `~/Library/Application Support/minecraft/mods`
   - **Linux**: `~/.minecraft/mods`
3. Copy the JAR file into the mods folder
4. Launch Minecraft with the Forge profile

### 3. (Optional) Install Sodium for 1.20.1

To access the in-game settings menu:

1. Download **Sodium 0.5.8+** for Forge from [Modrinth](https://modrinth.com/mod/sodium)
2. Place the JAR in your mods folder
3. (Optional) Install **Reese's Sodium Options** for a better UI

### 4. (Optional) Install Iris Shaders

For shader support:

1. Download **Iris** for Forge 1.20.1 from [Modrinth](https://modrinth.com/mod/iris)
2. Place the JAR in your mods folder
3. Download a shaderpack (e.g., BSL, Complementary) from [Shaderpack sources](https://www.shadersmod.com/)

## Configuration

### In-Game Settings (Sodium Required)

With Sodium installed, Interframe settings appear in **Video Settings**:

1. Press `Esc` → **Options** → **Video Settings**
2. Look for the **Interframe** page
3. Configure:
   - **Frame Generation**: Toggle on/off
   - **Synthesiser**: Blend / Reproject (default) / Timewarp / Neural
   - **Generated Frames**: 2x (1 frame inserted), 3x (2 frames), or 4x (3 frames)
   - **Reprojection Strength**: 0-100 (how much to warp camera motion)
   - **Translation Warp**: Toggle depth-based parallax compensation
   - **Look-Ahead**: Timewarp mode only (latency compensation)
   - **Max Warp/Frame**: Degrees above which to treat as a cut scene
   - **Frame Pacing**: 0-100 (frame presentation timing)
   - **In-Game Only**: Toggle frame generation on menus

### Manual Configuration (No Sodium)

If Sodium is not installed, edit the config file directly:

**File location**: `config/interframe.json`

**Example config**:
```json
{
  "enabled": true,
  "mode": "REPROJECT",
  "generatedPerReal": 1,
  "reprojectStrength": 100,
  "lookAhead": 60,
  "maxWarpDegrees": 45.0,
  "pacingStrength": 90,
  "inGameOnly": true,
  "translationWarp": true
}
```

**Key fields**:
- `enabled` (boolean): Master on/off switch
- `mode` (string): "BLEND" | "REPROJECT" | "TIMEWARP" | "NEURAL"
- `generatedPerReal` (0-3): Frames to insert per real frame (2x = 1, 3x = 2, 4x = 3)
- `reprojectStrength` (0-100): Rotation warp intensity
- `translationWarp` (boolean): Enable depth-based parallax compensation
- `inGameOnly` (boolean): Disable on menus/loading

## Performance Tuning

### If Experiencing Frame Rate Drops

1. **Reduce generated frames**: Start with 2x (1 frame inserted)
2. **Lower reprojection strength**: Try 75-80% instead of 100%
3. **Disable translation warp**: Set `"translationWarp": false` in config
4. **Switch to Timewarp mode**: Often faster than Reproject
5. **Check GPU**: Ensure drivers are up-to-date

### If Experiencing Visual Artifacts

1. **Increase max warp threshold**: Set `"maxWarpDegrees": 60.0` or higher
2. **Switch to Blend mode**: Eliminates warp artifacts (trades motion quality)
3. **Check with shaders off**: Disable Iris/shaderpacks to isolate the issue
4. **Verify Sodium compatibility**: Ensure you're using Sodium 0.5.8+

## Neural (RIFE) Backend Setup

### Requirements

1. **ONNX Runtime JAR** (e.g., `onnxruntime-1.18.0.jar`)
2. **RIFE Model** (e.g., `model.onnx` from a RIFE export)
3. **GPU with CUDA/DirectML support** (optional, CPU fallback available)

### Installation

1. **Download ONNX Runtime**:
   - CPU: https://repo1.maven.org/maven2/com/microsoft/onnxruntime/onnxruntime/1.18.0/
   - GPU (CUDA): https://repo1.maven.org/maven2/com/microsoft/onnxruntime/onnxruntime_gpu_cuda/1.18.0/

2. **Place in mods folder** (Forge will auto-load classpath JARs)

3. **Place model**:
   - Create folder: `.minecraft/config/interframe/`
   - Add model: `model.onnx` inside that folder

4. **Enable in settings**:
   - Video Settings → Interframe → Synthesiser → **Neural**
   - Or in config: `"mode": "NEURAL"`

5. **Check logs** for issues:
   - `[Interframe] ONNX model loaded successfully`
   - `[Interframe] ONNX Runtime not found — falling back to Reproject`

### Model Sources

- **RIFE v4.13 (recommended)**: https://github.com/hzwer/Practical-RIFE/releases
- **IFNet**: https://github.com/ltkong218/IFNet
- **CAIN**: https://github.com/myungsub/CAIN

## Troubleshooting

### Issue: Mod doesn't load

**Solution**:
1. Check Minecraft logs: `.minecraft/logs/latest.log`
2. Verify Forge 47.2.0+ is installed
3. Ensure Java 17+ is used (check launcher settings)
4. Check for conflicting mods

### Issue: No settings menu (Sodium not installed)

**Solution**: Install Sodium 0.5.8+ from Modrinth, or manually edit `config/interframe.json`

### Issue: Frame generation not working

**Solution**:
1. Check `Video Settings → Interframe → Frame Generation` is **enabled**
2. Verify GPU supports OpenGL 3.2+
3. Check for shader mod conflicts
4. Try Blend mode first to isolate GPU issues

### Issue: ONNX Runtime errors

**Solution**:
1. Verify `onnxruntime.jar` is in mods folder
2. Check logs for version incompatibility
3. Try CPU version first (remove GPU-specific JARs)
4. Ensure `config/interframe/model.onnx` exists and is valid

### Issue: Stuttering or low FPS

**Solution**:
1. Reduce generated frames from 4x to 2x
2. Disable Iris shaders temporarily
3. Lower render distance
4. Switch to Timewarp mode (lower GPU cost)
5. Update GPU drivers

### Issue: Ghosting or artifacts

**Solution**:
1. Try Blend mode (eliminates warp artifacts)
2. Increase `maxWarpDegrees` (higher = fewer cuts)
3. Disable `translationWarp` if depth issues occur
4. Verify Iris shaderpack is not interfering

## Compatibility Matrix

| Mod | Version | Status | Notes |
|-----|---------|--------|-------|
| Sodium | 0.5.8+ | ✅ Required for UI | Forge edition only |
| Iris | Latest | ✅ Compatible | Captures after Iris composites |
| Reese's Sodium Options | Latest | ✅ Compatible | Enhanced UI for Interframe menu |
| Foveate | (1.20.1 port) | ⚠️ Untested | Load Interframe **after** Foveate |
| Optifine | All | ❌ Incompatible | Use Iris instead |
| Fabulous Graphics | All | ✅ Compatible | Works fine with frame gen |

## Performance Expectations

**Typical metrics** on mid-range gaming PC:

- **2x generation** (60 FPS → 120 FPS effective): +5-15% GPU load, ~3ms latency cost
- **3x generation** (60 FPS → 180 FPS effective): +15-30% GPU load, ~8ms latency cost
- **4x generation** (60 FPS → 240 FPS effective): +30-50% GPU load, ~12ms latency cost

Actual performance depends on:
- GPU capability
- Render distance & chunk loading
- Shader complexity
- Shader pack (if using Iris)

## Reporting Issues

If you encounter problems:

1. **Check the logs**: `.minecraft/logs/latest.log`
2. **Collect system info**:
   - GPU model & driver version
   - Java version (run `java -version`)
   - Forge version
   - Sodium version (if installed)
3. **Open an issue** on GitHub with:
   - Description of the problem
   - Steps to reproduce
   - Log file excerpt
   - System information

## Getting Help

- **GitHub Issues**: [CihuyAkz/interframe/issues](../../issues)
- **Minecraft Forums**: Post in Forge mod forums
- **Discord**: Check mod community servers

## License

Interframe is released under the **MIT License**. See `LICENSE` file for details.
