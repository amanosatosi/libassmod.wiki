# All Tags

[← Basics (Read First)](https://github.com/amanosatosi/libassmod/wiki/Basics) · [Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [Typesetting picks](https://github.com/amanosatosi/libassmod/wiki/Tags-for-Typesetting) · [KFX picks](https://github.com/amanosatosi/libassmod/wiki/Tags-for-KFX) · [Other Stuff](https://github.com/amanosatosi/libassmod/wiki/Other-Stuff) · [Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Colorcoding)

**If you skipped [Basics (Read First)](https://github.com/amanosatosi/libassmod/wiki/Basics), go back and read it first.** This is the giant tag reference. It assumes you already know ASS BGR colors, inverse alpha, numbered borders, and why `\3a` intentionally affects the whole outline stack.

The format is inspired by [VSFilterMod's New Tags wiki](https://github.com/computerfan/VSFilterMod/wiki/New-Tags): each family tells you **what to type, what it does, and what breaks or has limits**. I've grouped similar tags so you don't have to scroll past ten nearly identical border entries.

**Notation:** `N` is a value unless it's the layer selector in `\Nb...` or `\Nbb...` (then it's 1–10). `...` means arguments documented in the section. ASS tags go inside `{...}` in a Dialogue text field. A numbered layer is not a separate Dialogue event.

## Quick tag locator

| Want to do... | Look for... |
| --- | --- |
| Four-corner, multistop or positioned gradients | `\vc`, `\va`, `\grd`, `\1gra`, `\Npgrd`, `\Nbpgrd`, `\pgrdalpha` |
| Ten text outlines | `\Nbs`, `\Nbc`, `\Nba`, `\Nbgrd`, `\Nbblur` |
| Gradient background boxes | `\bs4`, `\boxp`, `\boxr`, `\4grd`, `\Nbbgrd` |
| Furigana | `<base\|reading\|opposite>`, `\furis`, `\furim`, `\furichangepos` |
| Motion/warping | `\pos` inside `\t`, `\scale`, `\distort`, `\wtan`, `\clippos` |
| Curved and vertical text | `\ct`, `\ctan`, `\ctx`, `\cty`, `\vert` |
| Multi-column layout | `\col1`–`\col10`, `\colan`, `\colsp` |
| Karaoke paint | `\1bsc`–`\10bsc`, `\3svc`, `\3sgrd`, `\kO` |
| Modern drawings | `\draw1`, `\draw0`, `q`, `a`, hole and knockout commands |
| Decoration styling | `\ule`, `\sle`, `\ut`, `\st` and related tags |
| Perspective | `\mpersp` |
| Gradient wipes and contour directions | `\grds`, `\grdsd`, `iso`, `osi` |
| Arithmetic and reusable timing | `$width`, `$height`, `$dur`, `\t(10%,-10%,...)` |
| Extended style and timed actor metadata | `mangetsu-style`, `OBRCC`, `OBRCCS`, `OBRS` |
| Colored characters and Polka dots | `\cyc`, `\Nbcyc`, `\polc`, `\zpol` |
| Native phone chats | `\chatmode`, `\msg`, `\msgtime`, `\msgleft`, `\readmark` |
| Timed scrolling | `\scroll`, `\scrollt`, `\scrollsl`, `\scroll0` |
| Images and blend modes | `\img`, `\blend` |
| Actor styling defaults | `mangetsu-colorcoding` Comment metadata — [Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Colorcoding) |
| Furigana, multiborder details, special karaoke, random outlines and other helpers | [Other Stuff](https://github.com/amanosatosi/libassmod/wiki/Other-Stuff) |

**Convenient alpha reminder:** `\3a` affects **every native text border**, on purpose — useful when colorcoding provides the entire multiborder style but one italic thought line should have softer outlines. `\Nba` is for changing one particular ring. This doesn't mean `\3a` changes the text fill or all BS4 box rings.

---

## Extended fades and timed colors

Standard `\fad` makes text appear and disappear by changing alpha. Fine. But sometimes you want a lyric to emerge from **white** or a sign to fade out **to black** instead of just becoming transparent. I don't want a new event for something that basic.

### Syntax

```ass
\fad(fade_in_ms,fade_out_ms)
\fad(fade_in_ms,fade_out_ms,start_color,end_color)
```

The first two numbers retain normal ASS timing. The third color specifies the appearance at the start of the fade-in; the fourth specifies the destination at the end of the fade-out. Colors use normal ASS BGR notation (or the supported color input forms).

```ass
{\fad(300,300)}Classic alpha fade
{\fad(300,300,&HFFFFFF&,&H000000&)}White-to-normal, normal-to-black
```

A non-empty color argument normally means **RGB color fade on that side**, without classic alpha fading. Add `+a` to that argument if you want *both*:

```ass
{\fad(300,300,&HFFFFFF&+a,&H000000&+a)}RGB AND alpha
```

You can choose the two sides independently. An empty color field requests ordinary alpha fading for that side:

```ass
{\fad(300,300,,&H000000&)}Alpha fade in, fade out to black
{\fad(300,300,&HFFFFFF&,)}Fade from white, alpha fade out
{\fad(300,300,&HFFFFFF&+a,)}White + alpha in, plain alpha out
```

Malformed color input on one side falls back to classic alpha fade for that side, rather than scrambling the whole line.

### Precedence

This is a **final visible-color pass**. First, Mangetsu resolves styles, actor defaults, gradients, inline colors, animated `\t`, multiple borders, boxes and the other paint state. *Then* the active `\fad` window blends the final visible RGB from/toward the requested fade color.

```ass
{\1c&H0000FF&\t(0,500,\1c&H00FF00&)\fad(300,300,&HFFFFFF&+a,&H000000&+a)}Animated paint plus final color fade
```

That applies to visible primary and secondary paint, native outlines, shadows, applicable backgrounds and sampled gradients. It does not activate layers that weren't there: a zero-size border does not suddenly become visible because the fade would otherwise color it.

A color fade changes the subtitle's appearance, not the video behind it. That's what `\blend` is for.

---

## Gradients: four-corner, attached and positioned

There was a time when making a decent subtitle gradient meant stacking layers, masking things, or praying that your favorite VSFilterMod extension still worked. We can do better.

Mangetsu has **three gradient systems**: four-corner vector paint, attached multistop gradients, and positioned gradients. Each handles color and transparency in its own way. `\pgrdalpha` is part of the third system: it applies positioned alpha across non-box artwork together, rather than needing one tag for every layer.

### 1. Four-corner vector gradients: `\vc` and `\va`

`\vc` supports the VSFilterMod four-corner gradient format:

```ass
\vc(top_left,top_right,bottom_left,bottom_right)
\va(top_left_alpha,top_right_alpha,bottom_left_alpha,bottom_right_alpha)
```

Corner order is **TL, TR, BL, BR**. or
1, 2,
3, 4

```ass
{\1vc(&H0000FF&,&HFF0000&,&H00FF00&,&HFFFFFF&)}Four corners
{\1va(&H00&,&H80&,&H20&,&HFF&)}Alpha corners
```

`\vc` = `\1vc`; `\va` = `\1va`. The numbered variants target the usual four ASS paint faces:

| Face | Color | Alpha |
| --- | --- | --- |
| Primary fill | `\vc`, `\1vc` | `\va`, `\1va` |
| Secondary karaoke fill | `\2vc` | `\2va` |
| Ordinary outline | `\3vc` | `\3va` |
| Shadow / BS4 box fill | `\4vc` | `\4va` |

VSFilterMod-compatible four-corner coordinates use their existing logical-bitmap convention. Don't assume that a four-corner gradient on a rotated glyph is the same mathematical thing as a rotated screen-space linear gradient. It isn't.

### 2. Mangetsu's own gradient: `\grd`

Angles, arbitrary stops, and no need to manually split your text into ten color slices.

```ass
\grd(angle,first_color,last_color)
\grd(angle,first_color,position%,middle_color,last_color)
\1grd(angle,stops...)
```

`\grd` is an alias for `\1grd`. Color stop positions are percentages. Repeated positions are supported (useful for hard transitions). You can use up to **64 stops**.

```ass
{\grd(0,&H0000FF&,&HFF0000&)}Red on left, blue on right
{\grd(45,&H0000FF&,50%,&H00FF00&,&HFF0000&)}Three colors
{\1grd(90,$white,$black)}Vertical black-and-white gradient
```

`0` degrees progresses from left to right; `90` progresses downward in screen coordinates. Negative or greater-than-360 angles use the same rotation math.

#### Alpha gradients: `\1gra`

Same basic stop grammar, different channel. Use the numbered `\1gra` form for primary alpha:

```ass
{\1grd(0,&H0000FF&,&HFF0000&)\1gra(90,&H00&,&HFF&)}Color and transparency
```

Alpha values are inverse: `00` opaque, `FF` invisible. `\1gra` does **not** mean “set the angle of `\1grd`.” It's a separate alpha gradient with its own stops and angle.

#### Which layers support them?

| Target | Attached color | Attached alpha |
| --- | --- | --- |
| Primary | `\grd`, `\1grd` | `\1gra` |
| Secondary | `\2grd` | `\2gra` |
| First outline | `\3grd`, `\1bgrd` | `\3gra`, `\1bga` |
| Ordinary shadow / BS4 fill | `\4grd` | `\4gra` |
| Underline and strikeout | `\5grd` | `\5gra` |
| Native glyph border layer `N` | `\Nbgrd` | `\Nbga` |
| BS4 box ring `N` | `\Nbbgrd` | `\Nbbga` |

`N` is 1–10 for the border families. And yes, **BS4 box fills now use `\4grd`/`\4gra`** on the audited branch. Fourth-channel shadow paint still works outside BS4 mode.

#### Attached means *attached to the rendered target*

The gradient spans the target's visible painted area. Text, outlines, shadows and separate borders can have different sizes, so their gradients don't have to start and stop at the same places.

The angle is based on the rendered result. Moving text takes its attached gradient with it; clipping and karaoke reveals don't restart it for every visible piece.

### 3. Positioned color gradients: `\pgrd`, `\Npgrd`, `\Nbpgrd`

What if the gradient **shouldn't** follow the text? Make a rectangle in video/script coordinates, and let the text sample it as it passes through.

```ass
\pgrd(x1,y1,x2,y2,angle,stops...)
\Npgrd(x1,y1,x2,y2,angle,stops...)
\Nbpgrd(x1,y1,x2,y2,angle,stops...)
```

Here `N` is 1–5 for `\Npgrd`, or 1–10 for `\Nbpgrd`. `\pgrd` is an alias for `\1pgrd`.

| Target | Positioned color tag |
| --- | --- |
| Primary fill | `\pgrd`, `\1pgrd` |
| Secondary karaoke fill | `\2pgrd` |
| Ordinary first outline | `\3pgrd`, `\1bpgrd` (aliases) |
| Ordinary shadow / BS4 background fill | `\4pgrd` |
| Underline / strikeout | `\5pgrd` |
| Native glyph-border layers 1–10 | `\1bpgrd`–`\10bpgrd` |

```ass
{\1c&HFFFFFF&\pgrd(100,200,700,500,45,&H0000FF&,50%,&H00FF00&,&HFF0000&)}Text
{\bord6\3pgrd(100,100,800,600,90,$white,$black)}Outline gradient
{\bs4\boxp16\4pgrd(100,100,800,600,0,&H0000FF&,&HFF0000&)}Gradient box fill
```

These tags **don't draw rectangles on the screen**. They color the selected text, outline, shadow or box wherever it passes through that rectangle. Outside it, the target keeps its ordinary color; normal transparency still works.

**The fun part: yes, every supported positioned color-gradient variant works inside `\t`.** You can animate the field's rectangle coordinates, angle, and colors across different stop lists (even when the gradients use different stops). The field is *frame-positioned*, not attached to the subtitle: moving the text won't drag the field around, but explicitly animating its coordinates will move the field itself.

```ass
{\pgrd(100,100,800,600,0,$white,$black)\t(0,1000,\pgrd(200,150,900,650,90,$black,$white))}Moving color field
{\bord5\3pgrd(100,100,800,600,0,$white,$black)\t(0,1000,\3pgrd(100,100,800,600,90,$black,$white))}Animated outline gradient
```

`\Npgrd()` resets only that target's *positioned* color field (`\pgrd()` resets primary). `\3pgrd()` and `\1bpgrd()` reset the same first-border source. Empty resets inside `\t` do nothing; animate toward the desired colors instead. Switching directly between attached `\Ngrd` and positioned `\Npgrd` **inside one transform** is unsupported, because those use different coordinate systems. If no positioned gradient was active before `\t`, the target rectangle and angle are used immediately while colors interpolate from the current solid color.

where and why you want to use it? mainly kfx. if you want to make true gradients horizontally, instead of creating thousands of \clip lines, you can just use this.

#### The alpha counterpart: `\pgrdalpha`

Here's the difference: `\pgrd` colors one chosen paint target. **`\pgrdalpha` fades all the eligible non-box artwork together.** Useful when a lyric has a fill, three outlines, a shadow and some other nonsense, and you don't want to animate the transparency of each part separately.

```ass
\pgrdalpha(x1,y1,x2,y2,angle,alpha1[,position%,alpha2,...],lastAlpha)
```

```ass
{\bord5\shad6\pgrdalpha(100,100,800,600,90,$0,$255)}Text, outlines and shadow fade together
{\pgrdalpha(100,100,800,600,90,$0,$0)\t(0,1000,\pgrdalpha(100,100,800,600,90,$0,$255))}Animated alpha mask
```

It affects ordinary primary/secondary text, native text borders, shadows, furigana, fifth-channel decorations, drawings, image-filled text and other eligible non-box ink, including chat text. **It does not fade BS3/BS4 background boxes, box outlines/rings, or chat bubble/header backgrounds.** Their text is still affected.

`\pgrdalpha()` resets this one mask; `\r` also clears it. It is `\t`-able: coordinates, angle and alpha stops interpolate. There are no numbered `\Npgrdalpha` or `\Nbpgrdalpha` variants, and `\t(...,\pgrdalpha())` does not animate a reset. Use an opaque mask as your animated destination instead.

The big difference: `\Npgrd` colors one target, while `\pgrdalpha` fades eligible text, borders, shadows and other ink *together*.

you can use this on kfx as slowly revealing text. on typesetting, scrolling text effect.

### Native border gradients

**Text borders** and **box borders** have separate namespaces. Don't miss the extra `b`:

```ass
{\bord2\2bs6\2bgrd(0,&H0000FF&,&HFF0000&)\2bga(90,&H00&,&H80&)}Border
{\bs4\boxp12\bbs5\bbgrd(0,$white,$black)\2bbs4\2bbvc(&H00FF00&,&H0000FF&,&HFF0000&,&HFFFFFF&)}Box
```

- `\Nbvc` / `\Nbva`: four-corner **glyph outline ring** gradients.
- `\Nbgrd` / `\Nbga`: attached **glyph outline ring** gradients.
- `\Nbbvc` / `\Nbbva`: four-corner **BS4 box ring** gradients.
- `\Nbbgrd` / `\Nbbga`: attached **BS4 box ring** gradients.
- `\bbvc`, `\bbva`, `\bbgrd`, `\bbga`: box ring 1 aliases.

Box rings do **not** inherit the box fill gradient automatically. A box ring without explicit gradient paint still uses its ordinary solid fallback color/alpha.

### Resets, precedence, animation

Color and alpha are independent. A later solid color replaces only the color gradient on that paint face; alpha doesn't get thrown away unless you explicitly change alpha too. `\r` / `\rStyleName` restore the relevant style paint. Empty `()` and inline `0` reset the corresponding Mangetsu gradient, restoring inherited paint when configured (positioned resets require a current positioned source). Bad syntax should preserve the last valid paint rather than partially applying garbage.

`\t(...)` can animate vector gradients, Mangetsu gradient angles, stops, alpha, and the supported box gradient families. Different stop sets are reconciled using the renderer's stop-union rules; repeating a position is allowed.

```ass
{\1grd(0,&H0000FF&,&HFF0000&)\t(0,1000,\1grd(90,&HFF0000&,&H00FF00&))}Rotate the gradient
{\bs4\boxp18\4grd(0,$white,$black)\t(0,1000,\4grd(90,$black,$white))}Animated box
```

Positioned gradients and `\pgrdalpha` are `\t`-able too. The rectangle itself can animate on purpose, but it still stays in frame coordinates; moving text does not attach or drag it. Resets inside `\t` are ignored. Attached-to-positioned gradient transforms are also ignored because their coordinate spaces differ.

### Karaoke, drawings, and inheritance

Gradient paint stays attached to the established render masks; karaoke wipes reveal portions of that already-defined gradient instead of calculating a new gradient for every segment. `\kO` hides every paint layer until reveal. Furigana inherits paint through the shaped glyph state. Native vertical, columns, and curved text retain gradients wherever that layout combination is supported; see their separate restrictions.

For the first outline's **waiting karaoke color**, use `\3svc` or `\3sgrd`. There are no numbered waiting-outline gradient tags. See the relevant sections of this page.

---

## Native borders, BorderStyle and BS4 boxes

The goal here was to stop making five identical subtitle lines just because somebody wanted five outlines. That way lies madness.

### Native multiple borders: ten layers

`\bord` is **layer 1**. Every later enabled layer grows *outside* the earlier native outline. The sizes are per-layer thicknesses, not total radii.

```ass
{\bord2\2bs5\3bs4}Three rings
```

Cumulative outward thickness: 2, then 7, then 11 pixels. A missing intermediate layer contributes zero. Layers are rendered as non-overlapping rings, so semitransparent outer layers don't stack invisibly under the inner ring.

| Tag | Function |
| --- | --- |
| `\NbsN` | Border layer thickness |
| `\NbsxN`, `\NbsyN` | X/Y thickness |
| `\Nbc&HBBGGRR&` | Solid layer color |
| `\Nba&HAA&` | Layer-specific alpha |
| `\Nbvc(...)`, `\Nbva(...)` | Four-corner color/alpha gradient |
| `\Nbgrd(...)`, `\Nbga(...)` | Attached color/alpha gradient |
| `\NbblurN`, `\NbbeN` | Per-layer Gaussian blur / edge blur |
| `\Nbcyc(...)` | Per-layer color cycling |
| `\Nbpc`, `\Nbps`, `\Nbsp` | Per-layer Polka dots |

Replace the *first* `N` with layer **1–10**; replace the trailing size/radius `N` with an actual value. Examples: `\2bs5`, `\10bgrd(90,$white,$black)`.

#### Layer 1 and legacy ASS

- `\1bs` = `\bord`; `\1bsx` = `\xbord`; `\1bsy` = `\ybord`.
- `\1bc` = `\3c`.
- `\1bvc` = `\3vc`; `\1bva` = `\3va`.
- `\1bgrd` = `\3grd`; `\1bga` = `\3gra`.
- **Not so fast with alpha:** `\1ba` only affects border 1. Old `\3a` applies to **all ten** native border layers, including their gradient alpha fallback.

```ass
{\1bs2\1bc&HFFFFFF&\1ba&H00&\2bs6\2bc&H000000&\2ba&H80&}Text
```

#### Per-border blur

Global `\blur` / `\be` remain defaults. `\Nbblur` and `\Nbbe` override only their chosen ring. An explicit zero makes that ring sharp even if global blur is nonzero; a bare numbered blur clears the layer-specific override.

```ass
{\blur2\bord2\2bs5\2bblur6}A blurred outer ring
```

The normal `\shad`, `\xshad`, `\yshad` shadow follows the complete silhouette, not a separate independent shadow for each ring. `\r` returns border 1 to style settings and disables layers 2–10.

### BorderStyle switches: `\bs`

The *non-numbered* `\bs` is a completely different tag. It selects BorderStyle for the **whole event**. First valid tag wins, even if it appears after visible text; `\r` doesn't switch it later.

| Tag | Meaning |
| --- | --- |
| `\bs1` | Normal ASS outline |
| `\bs3` | Existing opaque box mode |
| `\bs4` | Mangetsu transform-aware background box |
| `\bs5` | Geometrically expanded border contours |

`\bs2` is not a supported override value.

Please don't confuse `\bs5` with `\5bs`: the latter would mean a fifth border's size, but its correct syntax is `\5bsN` with that *5* at the beginning. Yes, this naming has gotten silly. bs now means "bullshit" or something.

#### `\bs5`: geometric borders

Instead of smooth, blob-like ASS dilation, Mangetsu offsets actual glyph and vector outline geometry with sharp joins. Acute joins over the miter limit bevel instead of spawning spikes that reach another solar system. Works with all active native border rings, their colors, alpha, and gradients.

```ass
{\bs5\bord8\3c&H000000&}Sharp sign outline
```

### BorderStyle=4: one actual box

The normal ASS opaque-box look has a problem for signs: rotate the text and the background may still look like a boring axis-aligned block. Mangetsu's BS4 treats the box as a transformed **single event-level shape**.

```ass
{\an5\pos(640,360)\bs4\boxp16\boxr14\frz20}A ROTATED SIGN
```

| Tag | Purpose |
| --- | --- |
| `\box1`, `\box0` | Enable/disable BS4-like box mode |
| `\boxrN` | Corner radius in local script pixels |
| `\boxpN` | Extra padding on all sides |
| `\boxpxN`, `\boxpyN` | Additional horizontal/vertical padding |
| `\boxp(l,r,t,b)` | Independent left, right, top, bottom padding |
| `\boxpx(l,r)`, `\boxpy(t,b)` | Independent padding along each axis |
| `\4c`, `\4a` | Solid background fill color and alpha |
| `\4vc`, `\4va` | Four-corner background gradient |
| `\4grd`, `\4gra` | Attached multistop background gradient |
| `\4pgrd` | Fixed-frame positioned color field for the box fill |

The box is derived from local layout bounds, padded and rounded, then transformed alongside the event: rotation, projection, shear, `\distort`, `\scale`, `\fscx`/`\fscy`, position/movement and animated transforms. Rectangular, vector, inverse clips mask the final transformed shape. If a box is already rounded, a massive `\boxr` clamps sensibly to half the smaller dimension.

**Single event box means single geometry decision.** Paint, geometry, padding and ring settings are captured from the state of the *first visible glyph/drawing command*; tags appearing later do not make multiple unrelated boxes. Per-glyph `\rnd` doesn't reshape the whole background.

#### Native box borders: separate ten-layer system

These are **box rings**, not the ordinary glyph-outline rings:

| Box ring property | Tag family |
| --- | --- |
| Thickness | `\Nbbs` |
| Solid color | `\Nbbc` |
| Solid alpha | `\Nbba` |
| Four-corner gradient | `\Nbbvc`, `\Nbbva` |
| Attached multistop gradient | `\Nbbgrd`, `\Nbbga` |

`N = 1..10`. Ring 1 aliases: `\bbs`, `\bbc`, `\bba`, `\bbvc`, `\bbva`, `\bbgrd`, `\bbga`.

```ass
{\bs4\boxp12\boxr10\4grd(0,&H0000FF&,&HFF0000&)\bbs4\bbgrd(90,$white,$black)\2bbs6\2bbgrd(0,&H00FF00&,$white)}Fancy box
```

Every ring is an independent outward non-overlapping contour following the exact box transform. `\Nbbc` replaces that ring's color gradient; `\Nbba` its alpha gradient. Without explicit ring paint, it uses the **captured solid box color/alpha**, not its gradient.

#### Things BS4 does not do

- It doesn't create one box per glyph or per character-specific transform.
- `\4pgrd` **does** paint the BS4 box fill. `\pgrdalpha` leaves boxes alone, and there is no `\Nbbpgrd` for box rings.
- Polka, cycling and `\img` do not automatically become box-ring paint.
- Native chat bubbles have their own controls; don't assume BS4 background tags style them.

BS4 backgrounds use the fourth-channel gradient tags (`\4grd`/`\4gra`), while each outward box-border ring has its own gradient tags (`\Nbbgrd`/`\Nbbga`).

---

## Furigana and gyaku-furigana

For years we've been drawing the same Japanese reading twice, fixing the spacing manually, and hoping the next font doesn't ruin everything. **No.** Mangetsu can put furigana directly in the subtitle text. and yes. you can use it with different languages too. why should this be Japanese-only?

### The syntax

```ass
<base|furi>
<base|furi|gyaku-furi>
<base||gyaku-furi>
```

- **Base:** actual subtitle text.
- **Furi:** ordinary reading, placed on the normal annotation side.
- **Gyaku-furi:** the opposite-side annotation, useful for alternate readings, translations, name glosses, and all sorts of typesetting nonsense we used to build manually.

```ass
<明日|あした>また会う
<漢字|かんじ|KANJI>
<shinryuu|ရျှင်းလျှူး|နတ်နဂါး>
```

Furigana parsing is **enabled by default**. Only a valid bracket group with one or two unescaped `|` separators becomes furigana. would this be issue for backward compatibility? yes but not many people would do it plus the payoff is bigger than the risk.
`<hello>` stays literal text. `<base|furi|>` is equivalent to `<base|furi>`; the base must have content and at least one reading must have content.

Escaping exists: `\|\` is a literal pipe *inside a candidate group*. `<ABC\|\DEF|reading>` produces base `ABC|DEF`. Balanced override blocks inside groups don't split on their own `|`. Malformed groups fall back to ordinary visible text rather than corrupting the line.

### Furigana tags

| Tag | Purpose | Default |
| --- | --- | --- |
| `\furi0`, `\furi1` | Disable/re-enable furigana parsing | `1` |
| `\furisN` | Reading size, both axes, % of base | `50` |
| `\furisxN` | Reading X size % | `50` |
| `\furisyN` | Reading Y size % | `50` |
| `\furifspN` | Extra spacing between reading glyphs | `0` |
| `\furim(x,y)`, `\furim()` | Attachment-relative reading margins / restore style | Implicit zero |
| `\furipos(x,y)` | Legacy physical-axis reading offset | Automatic |
| `\furiap0`, `\furiap1` | Extra automatic reading gap | `1` |
| `\furiplaceauto0`, `\furiplaceauto1` | Special outward placement on exactly two lines | `0` |
| `\furichangepos0/1/2` | Vertical collision/spacing policy | `0` |
| `\furistyle0/1/2` | Horizontal reading-width policy | `0` |

`\furis45` means **45%**, not a literal 45-pixel font size. `\furisx` and `\furisy` adjust its axes independently. `\furifsp` works like `\fsp`, but only for the reading.

#### Reading margins (recommended) and manual positioning

```ass
{\furis45\furim(0,3)}<明日|あした>
```

X moves along the reading (right horizontally, down vertically). Positive Y increases distance from the base on the resolved attachment side; negative Y permits overlap. `\furim` supports fractional values, expressions, relative operands and animation. Explicit margins, including `(0,0)`, take precedence over `\furipos` regardless of order. `\furim()` restores the style value and its explicit/implicit status. With implicit margins, `\furipos(x,y)` remains available: positive X goes right, positive Y up. `\furipos()` restores the position fallback. `\furiap` controls the additional automatic gap, not the new margin axes. See [Furigana Margins](https://github.com/amanosatosi/libassmod/wiki/Furigana-Margins) for all attachment cases.

#### Outward two-line placement

```ass
{\furiplaceauto1}<上段|じょうだん>\N<下段|げだん>
```

When **exactly two visual lines** are laid out, ordinary reading goes above the top line and below the bottom line. The gyaku reading takes the opposite side. One line or three-plus lines use ordinary rules. Wrapping counts as visual lines.

#### The three `\furichangepos` modes

This one matters if you have long readings or both ordinary and gyaku-furi.

| Mode | What Mangetsu does |
| --- | --- |
| `0` | Compact. Adds vertical room only where annotation ranges actually collide in X. **Keeps the original base-text anchor.** |
| `1` | Legacy reserve-space model. furigana affects total block height and can move the base-text block. |
| `2` | Strict separation of full occupied line bands, even when annotations don't overlap horizontally. **Still keeps the original base-text anchor.** |

```ass
{\an8\pos(640,360)\furichangepos0}<漢字|かんじ|KANJI>\N<世界|せかい>
{\an8\pos(640,360)\furichangepos2}<漢字|かんじ|KANJI>\N<世界|せかい>
```

Mode 0 is the normal “don't move my carefully positioned sign unless actually needed” behavior. Mode 2 is for strict typographic clearance between complete annotation bands. Mode 1 retains old position-changing behavior for compatibility. All modes use the same horizontal collision accommodation for neighboring annotated groups.

#### Furigana width: `\furistyle`

- `\furistyle0`: the default overhang-friendly layout.
- `\furistyle1`: the alternate legacy overhang layout; base advance starts from the normally shaped text, as in mode 0.
- `\furistyle2`: shrink a reading horizontally if it's wider than its base (manga-style X-fit).

Modes 0 and 1 do not automatically shrink every long reading. Mangetsu keeps it centered over the base and inserts local clearance where adjacent *annotated groups* would collide. Unannotated ordinary text is not itself a furigana collision partner. This is far more useful than making the reading jump unpredictably over the next kanji.

### Furigana + karaoke

Karaoke tags belong inside **the reading**, not the base field:

```ass
<病|{\k30}や{\k26}ま{\k10}い>
<掴|{\k40}つ{\k60}か>ん{\k70}だ
```

The base region is associated with the reading's event-level timeline, and reading sections can participate in reveal karaoke. An empty karaoke segment still consumes timing. Main-side `\k` tags in a furigana group are intentionally ignored; don't try to time both sides independently. If you really need separate arbitrary animation, that's a different type of effect.

Colors, gradients, borders, shadow, transformations, and shaping are inherited through the actual glyph paint state, not approximated with another full-size subtitle line. Glyph clusters remain intact, including Myanmar marks and Japanese combining sequences.

---

## Typography, alignment and layouts

Some of these look like small tags, but they save an entire extra dialogue line when you need different alignment or awkward text placement.

### Global text alignment: `\tan1`–`\tan9`

Normal `\an` decides where the event is anchored. `\tan` lets you choose how the text aligns *inside that anchor* without changing the anchor itself.

```ass
{\an3\tan7\pos(1000,700)}Left-aligned text at a bottom-right position
```

The number uses the usual ASS numpad grid. Use `\ta` below when each line needs a different alignment. `\tan` doesn't move your `\pos` coordinates.

### Per-logical-line alignment: `\ta1`–`\ta9`

Use `\ta` to align individual logical lines, including lines on a curved path or inside native vertical mode.

```ass
{\an8\ta7}Left line\N{\ta5}Centered line\N{\ta9}Right line
```

The **first valid `\ta` on each logical line wins**. It even controls preceding text on that line. Later valid tags on that line set the inherited alignment for following lines. The last selection persists across subsequent `\N` lines until changed; `\r` does not erase it. A visually wrapped line shares its logical line's choice. Before an explicit selection, the style's inherited `\ta` or global `\tan` / `\an` supplies the default. See [Layout and Karaoke Updates](https://github.com/amanosatosi/libassmod/wiki/Layout-and-Karaoke-Updates).

### Curved text: `\ct`

A path, a line of text, and finally no Lua template just to place each character individually. `\ct` uses local ASS vector drawing commands:

```ass
{\an5\pos(960,540)\ct(m -400 0 b -250 -180 250 -180 400 0)}CURVED TEXT
```

Path grammar uses normal drawing commands:

```text
m x y
l x y [x y ...]
b c1x c1y c2x c2y x y
```

The path is **relative to the ASS positioning anchor**. Curved placement follows shaping clusters from HarfBuzz, not blindly spacing raw Unicode codepoints. That means Japanese, complex scripts, and Myanmar combining sequences stay joined. Multiline curves are supported: each visual line gets its own offset along the same path; `\ta` handles shorter line alignment.

| Tag | Meaning |
| --- | --- |
| `\ct(path)` | Place text along local vector path |
| `\ctan1`–`\ctan9` | Where the full curved block attaches to that path |
| `\ctxN` | Signed distance forward/back along the path |
| `\ctyN` | Signed distance along the path's normal |

`\ctan` uses the standard numpad 9 origin arrangement. Without it, curved attachment inherits `\an`. `\ctan` is a first-valid choice for the event. `\r` and `\rStyleName` do not change that choice, and it is not a smoothly interpolated alignment.

```ass
{\an5\pos(960,540)\ct(m -300 0 l 300 0)\t(0,1000,\ctx100)}Slide along path
{\an5\pos(960,540)\ct(m -300 0 l 300 0)\t(0,1000,\cty-50)}Lift from path
```

Positive `\cty` moves downward on a left-to-right horizontal path; negative moves upward. Both offsets are animatable. **Morphing the `\ct` path itself inside `\t` is not supported.** The path is re-sampled by arc length and extrapolates at its endpoint if text is longer than the path.

Curved text retains applicable borders, blur, shadow, gradients, common transforms, and progressive karaoke. **Native furigana, native scroll and semantic columns on the same event fall back to ordinary flat layout.** This is a deliberate limit, not deletion of text.

### Native vertical text

```ass
{\vert1\vtype1}日本語です。\N「縦書き」
{\vert1\vtype3}ဒီလာကြည့်ရအောင်မင်းစော်ရှိလို့လား
```

| Tag | Function |
| --- | --- |
| `\vert0` / `\vert1` | Ordinary horizontal / Mangetsu vertical layout |
| `\vtype0` | Automatic CJK/Latin/Myanmar unit choice |
| `\vtype1` | Force CJK-style cells |
| `\vtype2` | Force Latin optical spacing |
| `\vtype3` | Force Myanmar syllable optical spacing |
| `\vdir0` | Choose column direction from script mix |
| `\vdir1` | Columns advance left |
| `\vdir2` | Columns advance right |
| `\vspN` | Extra gap between vertical units |
| `\vcolspN` | Extra gap between columns |

These are **layout-time selections**. Put them before visible text; putting them inside `\t` won't relayout the event. In mixed-script mode (`\vtype0`), units choose their script-specific policy without breaking Myanmar syllables or rotating individual combining marks. CJK typically advances new columns left; other script mixes advance right unless `\vdir` overrides.

`\N` ends a column. Auto wrapping can open another column when the available height runs out. Normal `\an`, margins, `\pos`, `\move` anchor the final block. `\ta` sets per-column inner alignment; progressive karaoke runs top-to-bottom.

**Vertical furigana is supported.** The same `<base|furi|gyaku>` form puts normal furigana on the physical **right** and gyaku-furigana on the **left**, both reading top to bottom. `\furistyle2` fits an overlong reading along Y; `\furifsp` spaces it down the column. Karaoke reveals also progress top to bottom.

```ass
{\an5\vert1}<漢字|かんじ|カンジ>\N<世界|せかい>
```

Column direction doesn't swap the furigana sides. See the **Furigana and gyaku-furigana** section for the shared controls, and the native vertical example above for which side the readings occupy. You can also open the [native vertical furigana sample](https://github.com/amanosatosi/libassmod/blob/mangetsu/samples/native-vertical-furigana.ass).

### Native columns: `\col`

For status screens, game UI, or those signs with numbers that refuse to line up:

```ass
{\col1}HP|504\NMP|80\NAttack|1200{\col0}
```

`|` divides columns. `\N` starts the next row. `||` includes an empty spacer column. Ordinary pipes outside active column layout are ordinary text.

| Tag | Purpose |
| --- | --- |
| `\col1`–`\col10`, `\col0` | Select independent column group / leave native column layout |
| `\colan1`–`\colan9` | Horizontal alignment choice for a column (`1/4/7` left; `2/5/8` center; `3/6/9` right) |
| `\colspN` | Column gap in script pixels |

```ass
{\col1}HP|{\colan5\colsp24}:|{\colan6}504\NMP|:|80{\col0}
```

Active events in the same numbered group share the widest corresponding cells; other groups remain independent. Widths update when events enter or leave. The first defaults captured for a column win; later rows inherit their column's layout defaults. Different columns can carry separate fonts, colors and appearance settings. Changing a column's defaults in a later row won't replace the first ones.

**Karaoke timing is ignored in semantic column mode.** Don't construct a table expecting each cell to act as a timed syllable.

### Spacing and font improvements

- `\fsvpN`: additional vertical **glyph baseline shift** (not interline leading).
- `\fshpN`: additional **interline spacing/leading**; keep it distinct from `\fsp` character spacing.
- `\frsN`: VSFilterMod-style baseline skew; Mangetsu uses its documented `\an5`-anchored interpretation rather than promising identical VSFilterMod output.
- `\fscN`: unified/soft font-scale factor, in addition to `\fscx` and `\fscy`; **not** the same as `\scale`.
- `\5c` / `\5a`: independent underline/strikeout color and alpha. `\5grd` / `\5gra`: gradient paint on those decorations.

Mangetsu's font fallback/shaping preserves marks and handles underline/strikeout fallbacks for scripts and fonts that otherwise make the decoration look broken. Unicode decimal digits (including Burmese) are accepted in numeric fields. See [Basics](https://github.com/amanosatosi/libassmod/wiki/Basics).

---

## Motion, distortion and geometry

Welcome to the part of Mangetsu designed for sign typesetters who are tired of writing 300 lines of motion tracking keyframes.

### Animated `\pos` inside `\t`

Normal ASS doesn't provide this exact behavior. Mangetsu accepts `\pos` as an animatable target:

```ass
{\pos(500,500)\t(0,500,\pos(200,500))}Animated position
```

Multiple overlapping position transforms are **competing motion intents** rather than simple last-transform-wins. Results are evaluated from event-relative time, without depending on whichever frame you rendered before this one. That matters when scrubbing backward through an editor.

```ass
{\pos(500,500)\t(0,500,\pos(200,500))\t(250,800,\pos(700,500))}Overlapping motion
```

If two motion transforms overlap, preview the intermediate frames instead of assuming the second one simply cancels the first.

### Two meanings of scaling

`\fscx` and `\fscy` are ordinary **glyph** scale. Mangetsu's `\fscN` adds a unified soft glyph-scale multiplier. `\scaleN` is a **whole local object** percentage: glyphs, borders, shadow, blur, spacing, and box geometry scale together.

```ass
{\bord4\fscx200\fscy200}Bigger glyphs, roughly 4px border
{\bord4\scale200}Bigger complete object, effectively 8px border
{\scale100\t(0,1000,\scale200)}Growing object
```

`\scale` does **not** magnify global script coordinates, a `\pos` destination, or a video-frame clip. That's deliberate; your sign should grow without relocating to another galaxy.

### Bilinear distortion: `\distort`

Old VSFilterMod form is six values; Mangetsu adds eight so you can move **all four corners** and warp eligible multiline text through one domain.

```ass
\distort(u1,v1,u2,v2,u3,v3)
\distort(u1,v1,u2,v2,u3,v3,u0,v0)
```

**Corner order:** P1 top-right, P2 bottom-right, P3 bottom-left, and **P0 top-left is the final pair**. Yes, P0 comes last. It preserves compatibility with the existing six-value syntax.

```text
P0 ------ P1
 |         |
P3 ------ P2
```

Default P0 is `(0,0)`, P1 `(1,0)`, P2 `(1,1)`, P3 `(0,1)`. Six-value distortion works on line-local/same-style units; eight-value distortion can use a shared rectangle through multiline text. Both support `\t` animation of their pins.

```ass
{\distort(1.6,-0.2,1.6,1.2,0,1)}Sheared text
{\an5\distort(1,-0.15,1.2,1.15,-0.1,1.1,0.1,0.05)}FIRST\NLONG SECOND LINE
```

This is a **bilinear outline warp**, not a projective homography. Do not add `\perspective`: Mangetsu's documented interface is `\distort`.

#### Warped text anchor: `\wtan1`–`\wtan9`

When you deform several lines, anchoring only the original text metrics can put the finished warped block in the wrong place. `\wtan` anchors the union of final distorted glyph outlines using the familiar numpad grid. `\wtan8`, for example, makes the warped block's **top center** meet `\pos`.

```ass
{\an5\wtan8\pos(640,360)\distort(1,-0.2,1.25,1.2,-0.15,1)}A\NA LONGER LINE
```

Without `\distort`, `\wtan` doesn't change ordinary placement. It doesn't make border blur enlarge the alignment bbox. Invalid values and `\wtan` inside `\t` are ignored.

### Orthogonal projection: `\ortho`

- `\ortho0`: normal perspective projection (default).
- `\ortho1`: orthographic, no depth-based perspective divide.

`\frx`, `\fry`, `\frz`, `\fax`, `\fay`, and `\z` still matter, but `\ortho1` prevents the depth divide. It's discrete, not a smooth interpolation parameter.

```ass
{\ortho1\frx45\fry45}Flat-depth projection
```

`\zN` controls depth; `\frsN` supplies baseline skew. `\xblurN` and `\yblurN` supply independent Gaussian blur axes. The established `\blur`, `\be`, `\bord`, and anisotropic borders remain available.

### Move your clip without rewriting its path

Normal `\clip` / `\iclip` still define rectangle or vector masks. Mangetsu extends them with:

| Tag | Purpose |
| --- | --- |
| `\clippos(x,y)` | Translate current clip geometry |
| `\clipsN` | Uniform scale as percentage around the clip's bounding-box center |

```ass
{\clip(100,80,300,240)\clippos(20,-10)}Moved clip
{\clip(100,80,300,240)\clips125}Larger clip
{\clip(m 100 80 l 300 80 300 240 100 240)\t(0,1000,\clippos(120,-40)\clips140)}Animated vector clip
```

`\clips100` = original size; `\clips0` collapses toward the center. Both controls work with normal and inverse clips, rect/vector paths, and classic scaled-vector clip syntax. These act on the **clip geometry**; they don't change the subtitle's `\pos`. `\r` resets clip transform state. Signed values in `\clippos` are raw absolute coordinates; `~+`/`~-` express relative operands where supported.

### VSFilterMod movement paths

In addition to normal ASS `\move(x1,y1,x2,y2[,t1,t2])`, the parser supports:

| Tag | Meaning |
| --- | --- |
| `\mover(x1,y1,x2,y2,angle1,angle2,radius1,radius2[,t1,t2])` | Arc/polar movement |
| `\moves3(x1,y1,x2,y2,x3,y3[,t1,t2])` | spline motion(three-points) |
| `\moves4(x1,y1,x2,y2,x3,y3,x4,y4[,t1,t2])` | spline motion(four-points) |
| `\movevc(x1,y1[,x2,y2[,t1,t2]])` | Independent vector-clip motion |
| `\jitter(left,right,up,down,period[,seed])` | Position shaking |

These are VSFilterMod-inspired movement extensions. Their exact trajectories can differ from the reference renderer; validate critical legacy KFX against its original output. This wiki does not claim every spline implementation has pixel parity.

### Randomized outlines: `\rnd`

`\rndN` sets X, Y and Z deformation amplitudes together; `\rndx`, `\rndy`, `\rndz` set their individual components. `\rnds` sets a **hexadecimal** seed.

```ass
{\rnd30\rndsABC}Random boundary
{\rndx1\rndy2\rndz3\t(0,1000,\rnd30\rnds100)}Animated randomness
```

Mangetsu aims to reproduce VSFilterMod's characteristic random-outline movement, including some odd results at very large values. `\rndz` affects depth, not just sideways jitter. Randomness doesn't add extra room around your text or make BS4 backgrounds grow to cover every randomly displaced point.

**Compatibility warning:** very large amplitudes (around 20.5 and above) can give visibly lopsided results, just like the old renderer. Test old KFX scripts if that matters.

### Relative values and reset rules

For nonnegative numerical properties, `+N`/`-N` are relative to current values. Signed-domain properties use `~+N`/`~-N` for relative modifications; `-N` alone is an absolute negative value. In positional Y coordinates, `~+N` means upward. Percentages add percentage **points**, not multiplicative ratios.

```ass
{\fs50\fs-10}40px
{\frz30\frz~-10}20 degrees
{\pos(500,500)\pos(~+20,~-30)}(520,530)
```

Only documented eligible numeric parameters accept this interpretation. Don't put `~+` into arbitrary hex colors, karaoke `\N`, or bracket markup and hope for the best.

---

## Karaoke, outlines and reveal

ASS already has `\k`, `\kf`, `\K`, `\ko`, and `\kt`. Mangetsu keeps their baseline timing behavior, then adds two conveniences: a **different waiting-outline color** and an **entire-segment reveal**.

### Waiting outline paint

The normal first outline can have a separate paint source before its karaoke activation:

| Tag | Waiting-outline source |
| --- | --- |
| `\3sc&HBBGGRR&` | Solid color |
| `\3svc(c1,c2,c3,c4)` | Four-corner color gradient |
| `\3sgrd(angle,stops...)` | Mangetsu multistop color gradient |

These are counterparts to `\3c`, `\3vc`, and `\3grd`. They are *opt-in*. Without them, ordinary karaoke outline behavior is preserved. **Normal `SecondaryColour` is not automatically treated as outline paint.**

```ass
{\bord4\3c&HFFFFFF&\3sc&H0000FF&\k40}Hello {\k40}world
{\bord4\3sgrd(0,&H0000FF&,&HFF0000&)\kf80}Gradient sweep
```

With `\k`, the waiting outline changes at the start of its segment. With `\kf`, the same progressive frontier splits ordinary fill and first-outline paint. Reversed-direction progressive karaoke keeps its logical sources matched. `\ko` still suppresses outlines while waiting, regardless of secondary outline paint.

The three waiting-color tags replace one another as sources; later valid assignments win. The existing outline alpha remains the alpha channel, including gradient-alpha state where applicable. Bare `\3sc` restores the inherited waiting color or unsets it when absent; style resets restore the destination style defaults.

**All ten native rings support flat waiting colors** via `\1bsc`–`\10bsc`; `\1bsc` aliases `\3sc`. They use the normal karaoke frontier, retain their own active alpha and do not enable disabled rings. Rich waiting gradients remain first-ring-only. Unconfigured rings keep active paint. `\ko` and `\kO` still hide rings as appropriate. See [Layout and Karaoke Updates](https://github.com/amanosatosi/libassmod/wiki/Layout-and-Karaoke-Updates).

### Reveal karaoke: uppercase `\kO`

This tag is intentionally case-sensitive. `\kO` (capital O) is **not** the same as lowercase `\ko`.
this is ment to use in dialog lines instead of kfx lines.

Before a segment starts, `\kO` draws **nothing** from that segment: no primary fill, decorations, layer-1 outline, extra borders, or shadow. At its start it reveals the entire segment in its active appearance.

```ass
{\kO40}SURPRISE {\kO40}SECOND PART
```

It is instantaneous, not a progressive fill and not a faded transition. `\kt` and existing karaoke timing still apply. Scrubbing backward recomputes visibility from the current event time, so no state from an earlier frame should leak through.

Furigana groups follow the associated reading timing. Empty karaoke segments consume time but don't magically own visible characters. See the relevant sections of this page.

### Where gradients go

The gradient is sampled over the intended paint surface, **then** the karaoke slice reveals/hides that paint. A progressive wipe should not turn each syllable into a new local gradient unless that is how the artist explicitly divided the events/paint state.

Multiborder gradients and alpha, decorations, normal shadow, and supported layout geometry are all part of the final composed segment. Extra layers can have flat waiting colors, and `\kO` still suppresses them before reveal.

Curved karaoke uses shaped-cluster advances along the path and rotates the inline wipe with the tangent. Native vertical progressive karaoke wipes top-to-bottom. Semantic columns ignore karaoke timing. See the relevant sections of this page.

Normal ASS karaoke tags keep their normal timing units; these are appearance and reveal extensions, not a replacement for karaoke timing.

---

## Cycling, Polka and image fill

### Color cycling: `\cyc`

For the days when you want changing colors **without** writing an entire Aegisub template.

```ass
\cyc(mode,color1,color2,...)
```

- **Mode 1:** advance per HarfBuzz shaped **cluster**.
- **Mode 2:** advance per output **glyph** within a cluster.

A palette has **1–32** colors, repeats around the text, and resets its count when you apply a new cycle tag. Spaces and newlines don't advance the color counter. A furigana group inherits the palette color from its first corresponding base cluster without consuming an additional step.

```ass
{\cyc(1,&H0000FF&,&H00FF00&,&HFF0000&)}ABCDEF
{\cyc(2,&H0000FF&,&HFF0000&)}Glyph-by-glyph
```

| Tag | Paint target |
| --- | --- |
| `\cyc`, `\1cyc` | Primary fill |
| `\2cyc`, `\scyc` | Secondary fill |
| `\3cyc` | Ordinary outline |
| `\Nbcyc` | Native outline border layer N, N=1–10 |

A later solid color, vector gradient, `\grd`, fixed `\pgrd`, image fill, or matching-layer paint tag can replace the cycle source. A later cycle restarts at color one. Alpha and Polka changes don't themselves remove it. **`\cyc` inside `\t` is ignored**; it is a discrete pattern, not an interpolated time animation.

No color cycling for shadows, BS4 boxes, drawings, or native box rings.

### Polka

No. It's not about that famous ringmaster.

This is about **polka dots**.

I might add more shapes in the future, so I'll just call it “Polka” for now.

Anyway, Mangetsu paints staggered dots *inside existing subtitle masks*. It doesn't create a thousand little vector circles or change the glyph's geometry.

| Tag | What it controls |
| --- | --- |
| `\polc&HBBGGRR&` | Dot color on the primary face |
| `\polsN` | Dot diameter |
| `\polspN` | Distance between dot centers |
| `\1pol*`, `\2pol*`, `\3pol*` | Primary, secondary and outline equivalents |
| `\Nbpc`, `\Nbps`, `\Nbsp` | Numbered native border dot color/diameter/spacing |
| `\zpol`, `\zpol1` | Propagate primary Polka settings to supported text paint faces |
| `\zpol0` | Stop propagation |

The default dot spacing is 2.5 times its diameter if you don't specify `\polsp`. A missing color or size zero means no dots. Dot color overlays the underlying solid, gradient, or cycle color *at the dots*; it doesn't disable that base paint. Numeric and color Polka values participate in ordinary `\t` interpolation.

```ass
{\c&HFFFFFF&\polc&HFF80C0&\pols8\polsp20}Polka dots
{\bord4\2bs6\2bpc&H0000FF&\2bps4\2bsp12}Polka outer outline
{\zpol1\polc&H00FF00&\pols6}Propagated dots
```

`\zpol` propagates settings through primary/secondary fill, outlines, extra borders, and **furigana**. Explicit target settings override individual propagated values. Shadows, ASS drawings, decorations, backgrounds, and box rings remain outside the Polka system.

And yes: the name might survive even if I add more shapes. Changing all the tags would be annoying. 🗿

### Image fill: `\img`

Put an image texture inside text or another supported painted part. The syntax follows the VSFilterMod extension:

```ass
\img(path[,xoffset,yoffset])
\1img(path[,xoffset,yoffset])
\2img(path[,xoffset,yoffset])
\3img(path[,xoffset,yoffset])
\4img(path[,xoffset,yoffset])
```

`\img` = `\1img`. The numbered versions target primary, secondary, outline, and shadow, respectively.

```ass
{\img(textures/noise.webp)\bord0}Image-filled text
```

A later solid color or gradient assignment can replace the texture on that paint target. Normal alpha still applies.

**A practical warning:** keep the actual image file where your player/editor can find it, and check the final export. Not every player supports this extension. Also keep each image within your script's `PlayResX` × `PlayResY` size; larger ones can be rejected.

### What about `\blend`?

That controls **how subtitle colors mix with what's behind them**, rather than putting an image inside the text. Different players may display these effects differently; test the actual video or export you plan to use.

---

## Native phone chat UI

THIS exists because i am LAZY.

There are three ways to write the messages. All three feed the same underlying panel, bubble layout, shaping, paint, timing and clipping system.

### Chat mode 1: explicit messages

```ass
{\chatmode1\msgtitle(Miku)\msgm(Miku)\msgshowname1}{\msg(Miku)}Hello\N{\msg(Yurf)}Yo
```

- `\chatmode1`: explicit `\msg(...)` markup.
- `\msg(name)`: start message from speaker.
- `\msg(name,left)` / `\msg(name,right)`: explicit side.
- `\msgm(name)`: main speaker; goes on the **right** by default.
- `\msgshowname0` / `\msgshowname1`: hide/show sender labels.
- `\N` inside a message is a line break *inside its bubble*.

### Chat mode 2: lazy names and pipes

This is the one for people who don't want to type `\msg` forever.

```ass
{\chatmode2\msgtitle(Miku)\msgm(Miku)}|Miku:\NHello|\N|again|\N|Yurf:\NYo|\N|sorry|
```

`|Name:\Nbody|` starts a named message. Later `|body|` blocks inherit the last speaker **and side**. Plain `\N` between completed blocks doesn't create empty bubbles. Speakers other than `\msgm` appear on the left; with no configured main speaker, named messages default left.

Inside a mode-2 block, source sequence `\:\` gives a literal `:` in a name/body where otherwise `:\N` is the speaker boundary. The scanner also understands balanced override blocks and furigana like `<今日|きょう>`, so *their* pipes don't prematurely close a chat message.

### Chat mode 3: alignment shorthand

```ass
{\chatmode3\msgtitle(Miku)}{\ta7}Hello\N{\ta9}Yo\N{|}Another right-side message
```

At a message boundary, `\ta1/4/7` starts a left bubble and `\ta3/6/9` starts a right bubble. `\ta2/5/8` are reserved in this mode. `{|}` starts another message on the previous side; ordinary `\N` without a new boundary remains a bubble line break. This mode has no named-speaker identity.

The **first** valid `\chatmode1/2/3` in the event wins. They don't switch midway through an event. Pipes and `{|}` are ordinary text outside native chat mode.

### Panel, header, and bubble paint

Convenient existing color channels have chat meanings:

| Tag | Chat usage |
| --- | --- |
| `\1c`, `\1a` | Message body color/alpha |
| `\2c`, `\2a` | Speaker-name color/alpha |
| `\3c`, `\3a` | Bubble fill color/alpha |
| `\4c`, `\4a` | Outer panel color/alpha |
| `\msgtitle(name)` | Optional panel header/title |
| `\msgtitlec&HBBGGRR&` | Header/contact-name color |
| `\msgtitlegbc&HBBGGRR&` | Header background color |
| `\bubc`, `\buba` | Explicit bubble fill RGB/alpha |
| `\bubbc`, `\bubba`, `\bubbs` | Bubble ring color/alpha/thickness |
| `\bc`, `\ba`, `\bs` | Message **text outline**, separate from bubble ring |

Yes, chat has a `\bs` shorthand meaning a text outline size *in chat context*. Don't confuse it with the event-level BorderStyle selector in normal text. The parser's native-chat handling has its own precedence.

`\2c` additionally controls the header-name color when explicitly used. `\msgtitlec` overrides *header* color only and doesn't recolor message speaker names. The later assignment wins the shared header override.

```ass
{\chatmode2\msgtitle(Miku)\msgtitlec&H39C5BB&\msgtitlegbc&H223344&\msgm(Miku)}|Miku:\NHello|
```

### Left/right style presets

`\msgleft(...)` and `\msgright(...)` define separate side defaults. They **do not create messages**.

The tuple has **exactly 12 fields**:

1. textColor
2. textAlpha
3. nameColor
4. nameAlpha
5. bubbleColor
6. bubbleAlpha
7. bubbleBorderColor
8. bubbleBorderAlpha
9. bubbleBorderSize
10. textOutlineColor
11. textOutlineAlpha
12. textOutlineSize

```ass
{\chatmode2\msgm(Miku)\msgright(&HFFFFFF&,&H00&,&H39C5BB&,&H00&,&H332244&,&H20&,&HFF55CC&,&H10&,4,&H000000&,&H30&,2)}|Miku:\NHello|
```

An incomplete or malformed tuple is rejected as a whole. `\msgleft()` / `\msgright()` clear that side's preset. The priority is **style → actor defaults → side preset → explicit message tags**. With a preset, a one-off message override doesn't contaminate the next preset bubble. Without a preset, ordinary sequential inheritance continues.

### Message timing and entrance animation

| Tag | Meaning |
| --- | --- |
| `\msgstartcount(n)` | Messages already visible at event start |
| `\msgtime(t1,t2,...)` | Absolute reveal offsets (ms) for remaining messages |
| `\msganim(ms)` | Slide duration, default 250ms, zero = immediate |

Missing scheduled times leave subsequent messages hidden; equal times reveal simultaneously. This is **event-relative timing**, not cumulative per-message delays.

```ass
{\chatmode2\msgm(Miku)\msgstartcount(0)\msgtime(1000,3000)\msganim(250)}|Miku:\NFirst||Second|
```

The viewport scrolls old bubbles as the conversation grows, keeping the header fixed. Panel width/bubble width/height are currently bounded by internal UI ratios; it is not a general resizable full-screen browser.

### Sent/read marks

Right-side outgoing messages can show native receipts:

| Tag | Meaning |
| --- | --- |
| `\readmark0` | No mark |
| `\readmark1` | Sent: one check |
| `\readmark2` | Read: two checks |
| `\readtimeN` | Delay before sent becomes read, in milliseconds |

Receipts are **opt-in**: scripts without either tag have none. Once activated, the initial default mode is `\readmark2` with zero delay. `\readtime1245` is **without parentheses** and counts from **each message's own appearance time**, not from event start.

```ass
{\chatmode2\msgm(Miku)\readmark2\readtime1245\msgstartcount(0)\msgtime(1000,3000)}|Miku:\NFirst|\N|Second|
```

First bubble: sent at 1000ms, read at 2245ms. Second: sent at 3000ms, read at 4245ms. Mode-1/2 receipts require an actual main-speaker message on the right, not an arbitrary stranger explicitly placed there. Mode 3 uses right=outgoing. Incoming bubbles don't draw receipts.

### Limits and details

- `\r` resets chat paint/presets/receipt overrides and reapplies applicable actor defaults.
- Native chat's composite **panel geometry** does not rotate/shear/perspectively warp with the text. Glyphs may still carry ordinary transforms.
- Panel and bubble dimensions are not a freely animatable scene graph. `\t` numeric paint can apply where supported, but discrete preset/receipt and source grammar selectors are not interpolated.
- The scene/model is cached, but there is not yet a complete permanently shaped-layout cache for every message.

See the [phone-chat sample ASS](https://github.com/amanosatosi/libassmod/blob/mangetsu/samples/chat-modes.ass) for all three modes side by side.

---

## Native timed scrolling

One subtitle event, multiple lines, and an animated scroll without manufacturing 200 individually timed dialogue lines. This is the quality-of-life stuff I actually wanted from a renderer.

### Tags

| Tag | Meaning |
| --- | --- |
| `\scroll(direction,time[\|duration],signed_rows,...)` | Begin a scrolling context with timed incremental row cues |
| `\scrolltN` | Default animation duration for later cues, **300ms** initially |
| `\scrollslN` | Logical viewport showing N measured text rows |
| `\scroll0` | Make following content fixed/non-scrolling |

`\scroll` is a layout control, not an animated property inside `\t`. Cue times are event-relative milliseconds, and row numbers are incremental movement, **not** absolute scroll offsets.

### Direction, movement and reversal

- `ue` = upward.
- `shita` = downward.
- `sita` = exact lowercase alias for `shita`.
- Positive counts go in the selected direction; negative counts reverse it.
- `0` is an actual no-movement cue, not `\scroll0`.

```ass
\scroll(ue,3000,+3,5000,-1,7000,+2)
\scroll(shita,3000,+3,5000,-1)
\scroll(sita,3000|500,+4)
```

The first example moves up three measured rows, back one, then up two more. Result: net four rows up (when enough rows exist).

The older `\scroll(time,count,...)` without direction still works and defaults to **up**. New scripts should specify direction instead of asking the next reader to guess.

### Cue duration and overlap

```ass
{\scrollt300\scroll(ue,3000,6,5000|800,3,8000,2)}...
```

Durations here are 300, 800, 300ms. `time|duration` overrides `\scrollt` for one cue only. `\scrollt0` makes later ordinary cues immediate. Two overlapping cues contribute their time-dependent displacement independently, including when they point in opposite directions. They don't cancel one another's timing state.

Rows are measured from *actual shaped line geometry*: font metrics, different sizes, wrapping, line spacing, and furigana clearance. The current row cursor clamps to the participating row range; reversing moves backward through the actual previously traversed measured advances.

### Viewports and fixed footer

```ass
{\an7\scrollsl5\scrollt300\scroll(ue,2000,+1,3000,+1,4000|700,-1,5500,+2)}Message 1\NMessage 2\NMessage 3\NMessage 4\NMessage 5\NMessage 6\NMessage 7\NMessage 8\N{\scroll0}Typing...
```

The first eight messages participate in scrolling and get a viewport of five measured rows. **Typing...** is a fixed footer. Its fill, outline, shadow and background stay in place while earlier rows move.

A fresh `\scroll(...)` after a fixed region starts another scrolling context, potentially with a different direction. Rectangular and vector `\clip`/`\iclip` still apply; the logical viewport intersects an author's clip only for the scrolling participation region. The author's ordinary clip still affects fixed content.

### What moves?

Glyphs move with their fills, alpha, borders, multiborders, shadows, furigana, gradients, images, and attached paint. BS4 backgrounds can split by contiguous participation segments, so a scrolling block and fixed footer don't share one moving box.

**Positioned `\Npgrd`, `\Nbpgrd` and `\pgrdalpha` fields stay in frame coordinates** when text scrolls through them. You can separately animate those fields using `\t`.

### Reset, validation and restrictions

`\r` resets participation, viewport default, and scroll duration. Existing text already emitted in a context keeps its own participation state. Malformed cue lists are ignored atomically; bad timestamps/negative durations aren't silently interpreted as something else.

- Native chat uses its own message-scrolling system; this tag isn't a replacement.
- Native vertical mode currently scrolls its whole block as an aggregate row, not one individual vertical column per cue.
- No horizontal/diagonal scrolling or spline motion in this native scrolling system.
- Combining curved-text layout with native scrolling falls back to ordinary text layout.

Try the scrolling examples with several `\N`-separated rows to see how your chosen viewport height affects the result.

---

## VSFilterMod and blend compatibility

Imagine opening some old fansubber's VSFilterMod KFX template and watching it render without turning your laptop into an air fryer. That's part of the dream.

But “compatible” doesn't mean “looks identical under every font and every old template.” Here's what Mangetsu implements, and what you'll actually see when using it.

### Supported VSFilterMod-inspired families

| Family | Tags | Notes |
| --- | --- | --- |
| Four-corner paint | `\vc`/`\va`, `\1vc`–`\4vc`, `\1va`–`\4va` | Color/alpha at all four corners |
| Image fill | `\img`, `\1img`–`\4img` | Image textures; app support varies |
| Blend | `\blend0`–`\blend8`, named modes | Mix subtitle colors with what's behind them; app support varies |
| Uniform font scale | `\fsc` | Independent of Mangetsu full-object `\scale` |
| Vertical spacing | `\fsvp` | Mangetsu vertical glyph shift (differs from the VSFilterMod wiki description) |
| Baseline skew | `\frs` | Mangetsu's `\an5`-based semantics intentionally differ |
| Depth/projection | `\z`, `\ortho0/1` | Projection affects 3D transforms |
| Directional Gaussian blur | `\xblur`, `\yblur` | Independent axes |
| Path movement | `\mover`, `\moves3`, `\moves4` | Arc and spline movement |
| Vector-clip movement | `\movevc` | Independent from text positioning |
| Shake | `\jitter(...)` | Position jitter |
| Path randomness | `\rnd`, `\rndx`, `\rndy`, `\rndz`, `\rnds` | Reference quantization/RNG ordering reconstructed |
| Bilinear distortion | six-value `\distort(...)` | Eight-value form is a Mangetsu extension |

Mangetsu additionally has new features that were never part of original VSFilterMod: native furigana, ten-layer borders, gradient stop syntax, chat, scrolling, curves, semantic columns, attached boxes, and more. The point is *both* legacy compatibility and a less painful future.

### `\blend`: mix with what's underneath

Blend modes change how subtitles interact with the video or other subtitle content behind them. Think overlay, screen or multiply instead of just drawing an opaque color.

| Tag | Mode |
| --- | --- |
| `\blend0` | Normal alpha composition |
| `\blend1` / `\blend(over)` | Overlay |
| `\blend2` / `\blend(add)` | Add |
| `\blend3` / `\blend(sub)` | Subtract, source minus destination |
| `\blend4` / `\blend(mult)` | Multiply |
| `\blend5` / `\blend(scr)` | Screen |
| `\blend6` / `\blend(diff)` | Difference |
| `\blend7` / `\blend(rsub)` | Reverse subtraction variant |
| `\blend8` / `\blend(isub)` | Inverse subtraction variant |

Named forms are case-sensitive and intentionally compact; `\blend(multiply)` isn't the documented alias for `\blend(mult)`.

```ass
{\blend4\1c&H80C0FF&}Multiply against the actual video
```

`\blend3` is **clamped source minus destination**, not destination minus source. That operand order matters. `\blend` is a discrete selector even inside `\t`, not interpolated.

**Player compatibility:** Some applications may show an ordinary blend instead of the requested effect. Check your preview **and** the exported video before relying on a non-normal `\blend` mode.

### Exact-compatibility caveats

- **`\rnd`** preserves the recognizable reference randomness, including the rather strange high-amplitude behavior. Old fonts can still produce a different-looking outline.
- **`\frs`** intentionally follows the Mangetsu alignment model instead of duplicating every VSFilterMod quirk. Also note the current Mangetsu implementation treats `\fsvp` as a glyph Y shift and `\fshp` as added interline spacing, which differs from the terminology in some VSFilterMod references.
- **Gradients** use the documented source/target coordinate rules; VSFilterMod vector coordinates and Mangetsu attached multistop rectangles are separate systems.
- **`\img` and `\blend`** may look different or be unavailable in applications without support for these effects. Check playback and export.
- **`\distort`** six-value syntax is kept for compatibility; eight values add the fourth corner as a *final pair*.

### Unsupported: Lua

Mangetsu does not implement VSFilterMod's `\lua(...)` or inline Lua runtime. Don't list those as working Mangetsu tags. Old automation scripts can still run in the editor and generate ASS, but that is a different thing from running Lua inside a subtitle renderer.

For older extensions and reference examples, see [VSFilterMod's New Tags wiki](https://github.com/computerfan/VSFilterMod/wiki/New-Tags). It isn't a promise that every VSFilterMod feature is supported here.

---

## Native colorcoding defaults

This one is metadata rather than an override tag. Add a contiguous top block of `[Events]` `Comment` events with `Effect=mangetsu-colorcoding`; the `Name` is the actor and the `Text` is its default paint overrides. `mangetsu-colorcode-applied-styles` is the optional style whitelist.

Timed Dialogue carriers are also supported; see [Timed Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Timed-Colorcoding). Extended style defaults use `mangetsu-style`; see [Style Extensions](https://github.com/amanosatosi/libassmod/wiki/Style-Extensions). See **[Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Colorcoding)** for the actual format, inheritance rules, actor examples, and the multiborder `\3a` use case. The actor defaults are not fake Dialogue lines and should not be duplicated on every event.

## New tag families and metadata

The linked guides contain the syntax, examples and limitations for each newer family.

| Tag / syntax | Description | Guide |
| --- | --- | --- |
| `\draw1`, `\draw0` | Start/end modern drawing | [Modern Drawing](https://github.com/amanosatosi/libassmod/wiki/Modern-Drawing) |
| `q`, `a` | Quadratic Bézier and elliptical arc in modern drawings and vector clips | [Modern Drawing](https://github.com/amanosatosi/libassmod/wiki/Modern-Drawing) |
| `hm`, `hn`, `hl`, `hb`, `hq`, `ha`, `hs`, `hp`, `hc` | Subtract geometry within a modern paint component | [Modern Drawing](https://github.com/amanosatosi/libassmod/wiki/Modern-Drawing) |
| `km`, `kn`, `kl`, `kb`, `kq`, `ka`, `ks`, `kp`, `kc` | Knock out rendered pixels within a modern component | [Modern Drawing](https://github.com/amanosatosi/libassmod/wiki/Modern-Drawing) |
| `\ule`, `\sle` | Extend active decoration to common horizontal line bounds | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\ut`, `\st` | Decoration thickness | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\uy`, `\sy` | Decoration offset | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\upad`, `\spad` | Decoration end padding | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\urnd`, `\srnd` | Decoration corner radius | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\uc`, `\sc` | Decoration fill color | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\ua`, `\sa` | Decoration fill alpha | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\ugrd`, `\sgrd` | Decoration gradient | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\ubord`, `\sbord` | Decoration border thickness | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\ubc`, `\sbc` | Decoration border color | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\uba`, `\sba` | Decoration border alpha | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\ushad`, `\sshad` | Decoration shadow | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\ublur`, `\sblur` | Decoration blur | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\usep`, `\ssep` | Decoration outline separation | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\ulayer`, `\slayer` | Decoration rendering plane | [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| `\mpersp(u0,v0,u1,v1,u2,v2,u3,v3)` | Event-wide four-corner perspective | [Perspective](https://github.com/amanosatosi/libassmod/wiki/Perspective) |
| `\mpersp()` | Restore identity | [Perspective](https://github.com/amanosatosi/libassmod/wiki/Perspective) |
| `\furim(x,y)`, `\furim()` | Attachment-relative reading margins / restore default | [Furigana Margins](https://github.com/amanosatosi/libassmod/wiki/Furigana-Margins) |
| `\grds`, `\Ngrds`, `\Ngras` | Global and numbered gradient slide widths | [Gradient Transitions](https://github.com/amanosatosi/libassmod/wiki/Gradient-Transitions-and-Contour-Gradients) |
| `\Nbgrds`, `\Nbgas`, `\Nbbgrds`, `\Nbbgas` | Native and box-ring slide widths (ring-1 box aliases `\bbgrds`, `\bbgas`) | [Gradient Transitions](https://github.com/amanosatosi/libassmod/wiki/Gradient-Transitions-and-Contour-Gradients) |
| `\Npgrds`, `\Nbpgrds`, `\pgrds`, `\pgrdalphas` | Positioned color and global alpha slide widths | [Gradient Transitions](https://github.com/amanosatosi/libassmod/wiki/Gradient-Transitions-and-Contour-Gradients) |
| `\3sgrds`, `\3svcs` | Waiting first-outline slide width | [Gradient Transitions](https://github.com/amanosatosi/libassmod/wiki/Gradient-Transitions-and-Contour-Gradients) |
| `\Nvcs`, `\Nvas`, `\vcs`, `\vas`, `\Nbvcs`, `\Nbvas`, `\Nbbvcs`, `\Nbbvas`, `\bbvcs`, `\bbvas` | Four-corner gradient slide aliases | [Gradient Transitions](https://github.com/amanosatosi/libassmod/wiki/Gradient-Transitions-and-Contour-Gradients) |
| `\grdsd` | Independent global wipe direction | [Gradient Transitions](https://github.com/amanosatosi/libassmod/wiki/Gradient-Transitions-and-Contour-Gradients) |
| `iso`, `osi` | Additional angle keywords for supported border gradients and slide direction | [Gradient Transitions](https://github.com/amanosatosi/libassmod/wiki/Gradient-Transitions-and-Contour-Gradients) |
| `$start`, `$mid`, `$end`, `$dur`, `$width`, `$height`, `$left`, `$right`, `$center`, `$top`, `$bottom`, `$middle` | Numeric expression variables | [Numeric Expressions](https://github.com/amanosatosi/libassmod/wiki/Numeric-Expressions) |
| `\t(10%,-10%,...)` | Event-duration percentage transform timing | [Numeric Expressions](https://github.com/amanosatosi/libassmod/wiki/Numeric-Expressions) |
| `mangetsu-style` | Extended style metadata (Comment Effect, not an override tag) | [Style Extensions](https://github.com/amanosatosi/libassmod/wiki/Style-Extensions) |
| `OBRCC`, `OBRCCS`, `OBRS` | Timed actor/style metadata carriers (not override tags) | [Timed Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Timed-Colorcoding) |

## Additional parsing rules

- **Named colors:** `$white`, `$shiro`, `$siro`, `$black`, `$kuro` in supported Mangetsu color positions. They're shortcuts, not general color-name lookup.
- **Unicode decimal digits:** Numeric arguments, event times, relevant style and Script Info numeric fields accept Unicode `Nd` digits such as `၆၄၀`; hex color digits still use ASCII hex. Example: `{\pos(၆၄၀,၃၆၀)\scale၁၂၅}မြန်မာ`.
- **Relative operands:** Nonnegative properties accept `+N`/`-N` relative adjustments. Signed properties require `~+N`/`~-N`, because `-20` must still mean an absolute negative value. For directional `\pos` movement: X `~+` is **right**, X `~-` is **left**, Y `~+` is **up**, Y `~-` is **down**. See [Basics](https://github.com/amanosatosi/libassmod/wiki/Basics).
- **Invisible override separators:** `\N` inside `{...}` doesn't render a line break. For example, `{\an5\N\pos(640,360)\N\bord4}Sign` remains one line. A normal `\N` outside an override block still breaks the line.
- **Inherited classic ASS controls:** `\an`, `\pos`, `\move`, `\t`, `\clip`, `\iclip`, `\fs`, `\fn`, `\fscx`, `\fscy`, `\bord`, `\blur`, `\shad`, `\alpha`, `\r` and other standard tags still mean their normal ASS behaviors unless a section explains an extension. The goal of this page is to document Mangetsu's added and changed behavior, not reprint the entire ASS standard.

## Current deliberate limits

No VSFilterMod inline `\lua` extensions. There are no positioned alpha *per-layer* variants or positioned box-ring gradients; `\pgrdalpha` is the shared non-box opacity fade. Color cycling's palette isn't interpolated inside `\t`. Curved text with furigana, semantic columns or scrolling uses the normal flat layout for that combination. Semantic columns ignore karaoke timing. Vertical furigana **is supported**. Finally, don't assume that every old VSFilterMod template or every video player will give the exact same result.

[← Back to Basics (Read First)](https://github.com/amanosatosi/libassmod/wiki/Basics) · [Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [Tags Good for Typesetting](https://github.com/amanosatosi/libassmod/wiki/Tags-for-Typesetting) · [Tags Good for KFX](https://github.com/amanosatosi/libassmod/wiki/Tags-for-KFX) · [Other Stuff](https://github.com/amanosatosi/libassmod/wiki/Other-Stuff) · [Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Colorcoding)

---
