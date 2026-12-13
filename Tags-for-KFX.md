# Tags Good for KFX

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [Basics (Read First)](https://github.com/amanosatosi/libassmod/wiki/Basics) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags) · [Typesetting](https://github.com/amanosatosi/libassmod/wiki/Tags-for-Typesetting) · [Other Stuff](https://github.com/amanosatosi/libassmod/wiki/Other-Stuff)

If you've ever opened an old VSFilterMod KFX template, you know the feeling. The script is cool. The effect is cool. The renderer is getting approximately one frame per sometime. 💀

**This page is mainly inherited from VSFilterMod.** Mangetsu started as an attempt to make those old effects usable without killing the machine. The newer Mangetsu stuff is here too, but I'm not pretending I invented every tag in somebody else's KFX template.

This is a list of things I'd actually use. [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags) has the full syntax and the annoying little rules.

## Movement, because `\move` isn't the only possible path

Classic ASS `\move` goes from A to B. Fine, until you want an arc, a spline, an animated vector clip, or some shaking.

| Tag | What it does |
| --- | --- |
| `\mover(x1,y1,x2,y2,angle1,angle2,radius1,radius2[,t1,t2])` | Arc/polar movement |
| `\moves3(x1,y1,x2,y2,x3,y3[,t1,t2])` | Three-point spline movement |
| `\moves4(x1,y1,x2,y2,x3,y3,x4,y4[,t1,t2])` | Four-point spline movement |
| `\movevc(x1,y1[,x2,y2[,t1,t2]])` | Move a vector clip independently |
| `\jitter(left,right,up,down,period[,seed])` | Shake the text around |

```ass
{\moves3(100,400,480,150,900,400,0,1000)}Spline movement
{\jitter(2,2,2,2,60,1234)}Shaking
```

**It's `\moves3`, not `\move3`.** Same with `\moves4`. I don't want somebody losing thirty minutes of encoding because of one missing letter. 🗿

These forms are VSFilterMod-inspired. I wouldn't promise identical pixels or trajectories with every old template; check important legacy KFX in the original renderer if necessary.

## More VSFilterMod stuff worth keeping

### `\fsvp`, `\frs`, `\z`

```ass
{\fsvp10\frs15\z40\frx30}Tilted lyric
```

`\fsvp` shifts glyphs vertically. `\fshp` is for *line spacing*, not the same thing. `\frs` is a baseline skew with Mangetsu's documented alignment interpretation, and `\z` gives you depth for 3D projection. Some old KFX uses combinations that look cursed. That's the point.

### `\distort` and `\ortho`

```ass
{\distort(1.2,-0.2,1.1,1.2,-0.1,1)}Warp a syllable
{\ortho1\frx40\fry20\z30}Orthographic rotation
```

The six-value `\distort` is the old form. Mangetsu also supports eight values for all four corners, including multiline warping, and the pins animate with `\t`. `\ortho1` disables perspective shrinking with depth; `\ortho0` restores it.

### `\rnd` is random *shape*, `\jitter` is random *movement*

```ass
{\rndx1\rndy2\rndz3\rndsABC}Moving outline points
```

`\rnd` changes the outline itself. `\rndx`, `\rndy`, `\rndz` control the axes and `\rnds` is a hexadecimal seed. This is different from shaking the entire lyric with `\jitter`. The old VSFilterMod behavior gets weird with large values, and Mangetsu keeps some of that weirdness for compatibility.

### Images in lyrics: `\img`

```ass
{\img(textures/noise.webp)}Text with a texture
{\2img(textures/noise.webp)}Secondary karaoke texture
```

`\img` / `\1img`–`\4img` use image textures in supported applications. Keep the image files available, make them no larger than the ASS script resolution, and **check the export**. Not every player supports the effect.

### Blend with the video: `\blend`

```ass
{\blend(mult)\1c&H80C0FF&}Multiply
{\blend(scr)}Screen
```

Overlay, add, subtract, multiply, screen, difference, and other reference modes. These mix subtitle color with what's behind it rather than merely painting the same old color over everything. Some players will display normal alpha instead; preview **and** export before relying on them. [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags) has the complete modes and syntax.

## Mangetsu's own KFX painkillers

### Positioned gradients — stop making 200 `\clip` slices

This one's a big deal. Put a color field across a chosen **area of the screen** and let moving text pass through it. That replaces some truly ridiculous KFX constructions.

```ass
{\pos(640,360)\pgrd(100,100,1100,620,0,$white,$black)}Text moving through color
```

Use `\1pgrd` / `\2pgrd` for primary/secondary, `\3pgrd` for the first outline, `\4pgrd` for shadow/BS4 box fill, `\5pgrd` for decorations, and `\1bpgrd`–`\10bpgrd` for native text borders.

**Yes, all supported positioned color gradients animate inside `\t`.** Even the rectangle, angle and different color stops:

```ass
{\pgrd(100,100,800,600,0,$white,$black)\t(0,1000,\pgrd(200,150,900,650,90,$black,$white))}Animated color field
```

Moving the lyric won't drag that field along; its coordinates are in the video frame. Want to move the field? Animate the field itself.

### Global positioned alpha: `\pgrdalpha`

Maybe your lyric has a primary fill, five outlines and a shadow. You want one fade across the whole thing, not six different gradients.

```ass
{\bord5\shad6\pgrdalpha(100,100,800,600,90,$0,$0)\t(0,1000,\pgrdalpha(100,100,800,600,90,$0,$255))}Fade the effect
```

This fades non-box artwork together. BS4 backgrounds and chat-bubble backgrounds are left alone. It can animate its own rectangle, angle and alpha stops. `$0` is opaque and `$255` is transparent. There are no numbered versions; `\pgrdalpha()` resets outside transforms, not as an animated reset inside `\t`.

### `\pos` inside `\t` and relative directions

```ass
{\pos(500,500)\t(0,500,\pos(~+200,~+100))}Right 200 and up 100 over time
```

For position, `~+` on X means right and on Y means **up**. `~-` means left/down. Yep, different from increasing screen-Y. I'd rather use directions a human actually means.

Overlapping position transforms have special combination rules, so preview intermediate frames instead of assuming the last transform blindly wins.

### Move clips without rewriting their points

```ass
{\clip(m 100 80 l 300 80 300 240 100 240)\t(0,1000,\clippos(~+120,~+40)\clips140)}Moving, growing clip
```

`\clippos` moves and `\clips` uniformly scales the existing clip. Normal/inverse, rectangle/vector. Useful for KFX wipes **and** tracked signs.

### Extra colors, patterns, and karaoke

`\cyc(1,...)` cycles color per shaped cluster; `\cyc(2,...)` per output glyph. The palette itself doesn't interpolate inside `\t`. `\polc`, `\pols`, `\polsp` put Polka dots within the text masks; `\zpol1` propagates them to supported outlines.

`\3sc`, `\3svc`, and `\3sgrd` give the **waiting first outline** its own color or gradient. Uppercase `\kO` hides an entire karaoke segment until it starts. Lowercase `\ko` still has its old meaning.

```ass
{\bord4\3c&HFFFFFF&\3sc&H0000FF&\kf60}WAITING OUTLINE
{\kO40}RE{\kO40}VEAL
```

Furigana can have karaoke timing inside its reading. With `\vert1`, progressive wipes follow the vertical text top to bottom.

## More KFX toys

- [Numeric Expressions](https://github.com/amanosatosi/libassmod/wiki/Numeric-Expressions): reuse duration-relative transforms and layout-based effects.
- [Gradient Transitions and Contour Gradients](https://github.com/amanosatosi/libassmod/wiki/Gradient-Transitions-and-Contour-Gradients): animate a wipe instead of interpolating every pixel at once.
- [Modern Drawing](https://github.com/amanosatosi/libassmod/wiki/Modern-Drawing): paint components, curves, holes and knockouts.
- [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations): animate decoration geometry and paint.
- [Layout and Karaoke Updates](https://github.com/amanosatosi/libassmod/wiki/Layout-and-Karaoke-Updates): `\1bsc`–`\10bsc` give every native ring its own flat waiting color.

## When the override block becomes an entire novel

`\N` inside `{...}` is invisible. You can use it to separate pieces of a giant KFX block without producing another rendered line:

```ass
{\an5\pos(640,360)\N\1grd(90,$white,$black)\N\t(0,1000,\frz360)}LYRIC
```

Put `\N` **outside** the braces when you want an actual line break.

I'm not telling you to throw away your old VSFilterMod KFX and remake everything. A huge part of Mangetsu is letting those old templates live. The newer tags are just here so writing *new* KFX doesn't have to be such a pain.

**Next:** [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags) · [Other Stuff](https://github.com/amanosatosi/libassmod/wiki/Other-Stuff) · [Tags Good for Typesetting](https://github.com/amanosatosi/libassmod/wiki/Tags-for-Typesetting)
