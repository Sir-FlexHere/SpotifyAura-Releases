# Compatibility

| Component | 3.4.1 Beta target |
| --- | --- |
| Windows | Windows 11 x64 and Windows 10 22H2 x64 with its Windows .NET Framework 4.8 runtime |
| Spotify | Standalone per-user Spotify Desktop 1.3.13.2972 |
| Audio | Spotify-only capture needs Windows build 20348 or newer and explicit selection in Aura. System loopback is a separate opt-in. |
| Rendering | A working WebGL 2 graphics stack in Spotify is required for animated scenes. |

Aura keeps Spotify updates enabled. When Spotify moves to a different build, wait for a compatible Aura release. Aura detects unsupported editions, existing modifications, and incomplete Aura files before applying changes. The development and qualification matrix still includes clean Windows desktops and the remaining live features.
