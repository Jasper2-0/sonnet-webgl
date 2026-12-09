# sonnet — threestate (Assembly 2001, 64k intro)

A from-scratch JavaScript/WebGL2 restoration of *sonnet* by threestate, which
won the Assembly 2001 combined 64k intro competition.

Everything is **generated at runtime from the original binary's own data**:
the textures come from the intro's texture-generator bytecode, the meshes from
its parametric generators, the font atlas is rasterised in the browser, and the
music is rebuilt from four compressed streams embedded in the executable. No
texture, mesh or audio asset is shipped.

Press **start** (or Enter) on the title card. Then:

| key | action |
|---|---|
| `1`–`9`, `0` | jump to a scene |
| `[` `]` | ±1 order |
| `,` `.` | ±8 rows |

Useful URL parameters:

**The default is the remaster**: textures re-generated at 2×, the font atlas
at 2×, and a render scale that follows the window's real pixels. It also
corrects the defects found since: the missing shadow bake, the normal
transform, the flower stem the original never drew, and a stereo-panning bug in
the music. **`?original`** is the 2001 build, as it ran, bugs included; the
title card links to both.

| parameter | effect |
|---|---|
| `?debug&start=beach` or `?debug&start=0x1200` | boot straight into a scene (debugging; with `?debug`, keys 1–9, 0, `[` `]` `,` `.` jump) |
| `?original` (or `?quality=original`) | the 2001 build's own behaviour, bugs included |
| `?texscale=1`, `2` or `4` | texture grid (default 2) |
| `?fontscale=1`, `2`, `4`, `8` | font atlas supersampling (default 2) |
| `?render=N` | pin the render scale (1 = 640×480; 6 = 3840×2880) |
| `?aniso=16` | anisotropic filtering on the terrain detail map |
| `?lighting=legacy` | disable the shadow bake + D3D-correct normals |
| `?audio=party` | the original's stereo-panning bug |
| `?assets=baked` | download prebaked assets instead of generating |

**Requires WebGL2 and a user gesture to start audio.** If the screen stays
black, open the console — uncaught errors and WebGL context loss are painted
on screen with escape-hatch URLs.
