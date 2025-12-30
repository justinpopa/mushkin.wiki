# MiniWindow Functions

Functions for creating and drawing miniwindows.

**47 functions**

| Function | Description |
|----------|-------------|
| [WindowAddHotspot](Lua-API-0.1.0-WindowAddHotspot) | Creates an interactive hotspot (clickable area) in a miniwindow. |
| [WindowArc](Lua-API-0.1.0-WindowArc) | Draws an arc (portion of an ellipse outline) from start point to end point. |
| [WindowBezier](Lua-API-0.1.0-WindowBezier) | Draws a Bezier curve through the specified control points. |
| [WindowBlendImage](Lua-API-0.1.0-WindowBlendImage) | Draws an image with opacity and blend modes for visual effects. |
| [WindowCircleOp](Lua-API-0.1.0-WindowCircleOp) | Draws circles, ellipses, and rounded rectangles with various styles. |
| [WindowCreate](Lua-API-0.1.0-WindowCreate) | Creates a new miniwindow or updates an existing one. |
| [WindowCreateImage](Lua-API-0.1.0-WindowCreateImage) | Creates an 8x8 monochrome image from row bit patterns. |
| [WindowDelete](Lua-API-0.1.0-WindowDelete) | Deletes a miniwindow and frees all associated resources including fonts, images, and hotspots. |
| [WindowDeleteAllHotspots](Lua-API-0.1.0-WindowDeleteAllHotspots) | Deletes all hotspots from a miniwindow. |
| [WindowDeleteHotspot](Lua-API-0.1.0-WindowDeleteHotspot) | Deletes a specific hotspot from a miniwindow. |
| [WindowDragHandler](Lua-API-0.1.0-WindowDragHandler) | Sets up drag-and-drop handling for a miniwindow hotspot. |
| [WindowDrawImage](Lua-API-0.1.0-WindowDrawImage) | Draws a loaded image to the miniwindow with optional scaling and sprite sheet support. |
| [WindowDrawImageAlpha](Lua-API-0.1.0-WindowDrawImageAlpha) | Draws a 32-bit image using its embedded alpha channel for transparency. |
| [WindowFilter](Lua-API-0.1.0-WindowFilter) | Applies a pixel filter to a rectangular region. |
| [WindowFont](Lua-API-0.1.0-WindowFont) | Creates or updates a named font for use with WindowText. |
| [WindowFontInfo](Lua-API-0.1.0-WindowFontInfo) | Returns information about a font in a miniwindow. |
| [WindowFontList](Lua-API-0.1.0-WindowFontList) | Returns a table of all font IDs defined in a miniwindow. |
| [WindowGetImageAlpha](Lua-API-0.1.0-WindowGetImageAlpha) | Extracts the alpha channel from a 32-bit image and draws it as a grayscale image (white = opaque, black = transparent). |
| [WindowGetPixel](Lua-API-0.1.0-WindowGetPixel) | Gets the color of a single pixel. |
| [WindowGradient](Lua-API-0.1.0-WindowGradient) | Fills a rectangle with a smooth gradient between two colors. |
| [WindowHotspotInfo](Lua-API-0.1.0-WindowHotspotInfo) | Gets information about a miniwindow hotspot. |
| [WindowHotspotList](Lua-API-0.1.0-WindowHotspotList) | Returns a table of all hotspot IDs in a miniwindow. |
| [WindowHotspotTooltip](Lua-API-0.1.0-WindowHotspotTooltip) | Sets or updates the tooltip text for a hotspot. |
| [WindowImageFromWindow](Lua-API-0.1.0-WindowImageFromWindow) | Copies the contents of another miniwindow as an image. |
| [WindowImageInfo](Lua-API-0.1.0-WindowImageInfo) | Returns information about a loaded image. |
| [WindowImageList](Lua-API-0.1.0-WindowImageList) | Returns a table of all loaded image IDs in a miniwindow. |
| [WindowImageOp](Lua-API-0.1.0-WindowImageOp) | Draws shapes using an image as a brush pattern for fills. |
| [WindowInfo](Lua-API-0.1.0-WindowInfo) | Returns various information about a miniwindow. |
| [WindowLine](Lua-API-0.1.0-WindowLine) | Draws a line between two points. |
| [WindowList](Lua-API-0.1.0-WindowList) | Returns a table of all miniwindow names in this world. |
| [WindowLoadImage](Lua-API-0.1.0-WindowLoadImage) | Loads an image file into a miniwindow for later drawing. |
| [WindowLoadImageMemory](Lua-API-0.1.0-WindowLoadImageMemory) | Loads an image from a string containing raw image data. |
| [WindowMenu](Lua-API-0.1.0-WindowMenu) | Shows a popup context menu and returns the selected item number. |
| [WindowMergeImageAlpha](Lua-API-0.1.0-WindowMergeImageAlpha) | Draws an image using a separate grayscale image as an alpha mask. |
| [WindowMoveHotspot](Lua-API-0.1.0-WindowMoveHotspot) | Moves or resizes an existing hotspot to a new location. |
| [WindowPolygon](Lua-API-0.1.0-WindowPolygon) | Draws a polygon from a series of points. |
| [WindowPosition](Lua-API-0.1.0-WindowPosition) | Changes the position of an existing miniwindow without recreating it. |
| [WindowRectOp](Lua-API-0.1.0-WindowRectOp) | Draws rectangles with various operations. |
| [WindowResize](Lua-API-0.1.0-WindowResize) | Resizes a miniwindow and recreates its drawing surface. |
| [WindowScrollwheelHandler](Lua-API-0.1.0-WindowScrollwheelHandler) | Sets up mouse scroll wheel handling for a hotspot. |
| [WindowSetPixel](Lua-API-0.1.0-WindowSetPixel) | Sets the color of a single pixel. |
| [WindowSetZOrder](Lua-API-0.1.0-WindowSetZOrder) | Sets the z-order of a miniwindow for controlling draw order. |
| [WindowShow](Lua-API-0.1.0-WindowShow) | Shows or hides a miniwindow. |
| [WindowText](Lua-API-0.1.0-WindowText) | Draws text using a previously created font. |
| [WindowTextWidth](Lua-API-0.1.0-WindowTextWidth) | Measures the width of text without drawing it. |
| [WindowTransformImage](Lua-API-0.1.0-WindowTransformImage) | Applies an affine transformation to an image (rotate, scale, skew). |
| [WindowWrite](Lua-API-0.1.0-WindowWrite) | Saves the miniwindow contents to an image file. |

---

[[Back to API Index|Lua-API-0.1.0]]