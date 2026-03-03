# SetCursor

**Category:** [[Settings Functions|Lua-API-0.0.0-dev-Settings]]

```lua
world.SetCursor(...)
```

SetCursor - Set the mouse cursor shape

Lua signature: code = SetCursor(cursor_type)

Cursor types (from methods_output.cpp):
-1 = No cursor (hide cursor)
0 = Arrow (normal)
1 = Hand (pointing hand)
2 = I-beam (text cursor)
3 = Cross
4 = Wait (hourglass)
5 = Up arrow
6 = Size NW-SE
7 = Size NE-SW
8 = Size E-W (horizontal)
9 = Size N-S (vertical)
10 = Size all (four-way arrows)
11 = No (forbidden - circle with slash)
12 = Help (question mark)

---

*Source: `world_settings.cpp` line 2080*