# PlaySoundMemory

**Category:** [[Sound Functions|Lua-API-0.0.0-dev-Sounds]]

```lua
world.PlaySoundMemory(buffer, data, loop, volume, pan)
```

Play a sound from an in-memory buffer. In the original MUSHclient this
passed raw PCM/WAV data directly to the sound driver. Mushkin uses
Qt Multimedia which requires a file path or a QMediaContent source and
does not support raw memory buffers in a cross-platform way.

This function is a stub that returns eCannotPlaySound to inform the
caller that memory-buffer playback is not supported. Use PlaySound()
with a file path instead.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `buffer` | number | Buffer slot number (1-10) |
| `data` | string | Raw audio data (binary — ignored in this implementation) |
| `loop` | boolean | Whether to loop (optional) |
| `volume` | number | Volume -100..0 (optional) |
| `pan` | number | Stereo panning -100..100 (optional) |

## Returns

**number**: Error code:
  - eCannotPlaySound (30004): Memory-buffer playback not supported

## Example

```lua
-- This will always fail; use PlaySound with a file path instead
local result = PlaySoundMemory(1, audio_data)
if result ~= 0 then
    Note("Memory sound not supported, using file")
    PlaySound(1, "sounds/alert.wav", false, 0, 0)
end

```

## See Also

[[PlaySound|Lua-API-0.0.0-dev-PlaySound]], [[Sound|Lua-API-0.0.0-dev-Sound]], [[StopSound|Lua-API-0.0.0-dev-StopSound]]

---

*Source: `world_sounds.cpp` line 101*