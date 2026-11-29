# Knulli Quirks

This reference records Knulli-specific behavior discovered while deploying Sharp-Shimmerless-2. It supplements the generic [RetroArch handheld agent guide](RETROARCH-HANDHELD-AGENT-GUIDE.md); none of these paths or behaviors should be assumed on another operating system. Knulli is built on Batocera, so much of this may also apply to Batocera, but that has not been verified.

Add new platforms as separate sections. Record the Knulli version, hardware, mount evidence, configuration mechanism, and whether runtime rendering was visually verified.

## RK3326 (legacy `gl`)

The following details were verified over SSH on one Knulli handheld on 2026-11-29. Future Knulli images can differ.

### System and storage

- `/etc/os-release` reports `Batocera.linux 42` (Knulli's base); kernel `4.4.189`, `aarch64`.
- The owner reports the same SoC and GPU as an RK3326 / Mali-G31 Rocknix device, but this image had no Vulkan installed, so RetroArch runs the legacy `gl` driver with GLSL presets.

| Mount | Evidence | Relevant content |
| --- | --- | --- |
| `/boot` | `/dev/mmcblk0p1`, vfat, read-only | System image. |
| `/userdata` | `/dev/mmcblk1p1`, `fuseblk` (exFAT/NTFS-style) | Configuration, ROMs, and shaders. |

This mapping is not a generic rule. Verify `/proc/mounts` on each device.

### Configuration and shader layout

Settings live in `/userdata/system/knulli.conf` (not `batocera.conf`). This device used:

```ini
global.gfxbackend=gl
global.shaderset=sharp-shimmerless-2-gamma-8bfbo-safe
```

The shader files sit in three places under `/userdata/shaders/`:

```text
/userdata/shaders/Sharp-Shimmerless-Shader-2/                 repository tree (shaders_glsl/, shaders_slang/, ...)
/userdata/shaders/ss2-presets/<preset>.glslp | .slangp        #reference wrappers
/userdata/shaders/configs/<preset>/rendering-defaults.yml     shader set selected by global.shaderset
```

Each wrapper references the repository tree with a relative path, for example:

```text
#reference "../Sharp-Shimmerless-Shader-2/shaders_glsl/sharp-shimmerless-2-gamma-8bfbo-safe.glslp"
```

Each shader set names the wrapper without an extension, and turns shaders off for LCD and Game & Watch systems:

```yaml
default:
  shader: ss2-presets/sharp-shimmerless-2-gamma-8bfbo-safe
lcdgames:
  shader: none
gameandwatch:
  shader: none
```

Because preset names are stable, updating the shader only requires replacing `/userdata/shaders/Sharp-Shimmerless-Shader-2/`. The wrappers, shader sets, and `knulli.conf` stay unchanged.

### SSH access

- The SSH server is `dropbear`, logging in as `root` with a password. Root's home is `/userdata/system`.
- **Key authentication does not work out of the box.** `/userdata` is `fuseblk`, so every file reports `rwxrwxrwx` and `chmod` has no effect. Dropbear rejects `/userdata/system/.ssh/authorized_keys` because of those permissions, so keys added there are ignored and the password is still required.
- Extracting a tar archive prints `Cannot change ownership` for every file, because the filesystem cannot store ownership. This is harmless; verify file contents with checksums instead.
- macOS `tar` adds AppleDouble `._*` files unless `COPYFILE_DISABLE=1` is set.

### Deployment record

- 2026-11-29: Replaced the former 1-pass `8bfbo-safe` tree with the 2-pass sRGB8-intermediate version, including `SRGB_FBO_PROBE`. The previous tree was backed up to `/userdata/system/backup/Sharp-Shimmerless-Shader-2-20261129-055319.tar`. All 37 files were confirmed by SHA-256.

### Observed performance

- The former 1-pass `8bfbo-safe` shader ran visibly at roughly 20–30 FPS on legacy `gl`, while RetroArch's FPS counter still showed 60. `non-gamma-fast` and no shader ran smoothly. RetroArch's counter measures frames submitted, not frames displayed, so judge smoothness by eye, with a slow-motion video, or with `GALLIUM_HUD=fps`.
- The 2-pass sRGB8 version has **not yet been visually verified** on this device. Confirm smooth motion and a normal (non-magenta) image during colorful gameplay. Solid magenta means the sRGB framebuffer is missing or decoded after filtering; switch to `non-gamma-fast`.
