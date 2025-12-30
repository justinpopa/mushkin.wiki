# FilterPixel

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.FilterPixel(pixel, operation, options)
```

Applies a filter operation to a single pixel.

Based on methods_miniwindows.cpp FilterPixel function.
Reference: https://www.gammon.com.au/scripts/doc.php?function=FilterPixel

Operations:
1: Noise, 2: MonoNoise (use WindowFilter for these)
7: Brightness (additive), 8: Contrast, 9: Gamma
10-12: Red brightness/contrast/gamma
13-15: Green brightness/contrast/gamma
16-18: Blue brightness/contrast/gamma
19: Grayscale (linear), 20: Grayscale (perceptual)
21-24: Brightness multiply (all/R/G/B)
27: Average (returns unchanged)

---

*Source: `world_utilities.cpp` line 4484*