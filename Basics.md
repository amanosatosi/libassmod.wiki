# Basics (Read First)

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · **[All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags)** · [Typesetting](https://github.com/amanosatosi/libassmod/wiki/Tags-for-Typesetting) · [KFX](https://github.com/amanosatosi/libassmod/wiki/Tags-for-KFX) · [Other Stuff](https://github.com/amanosatosi/libassmod/wiki/Other-Stuff)

Before all the new tags, please read this. A lot of Mangetsu's features reuse the same numbering, paint channels, and behavior, so explaining them twenty different times would make this wiki longer than a seasonal anime's production credits.

## What Mangetsu is (and isn't)

Mangetsu is **an ASS renderer**, not a new subtitle file format(yet). Most ordinary ASS works the usual way. Mangetsu adds both VSFilterMod-compatible tags and its own extensions. It's made to be very backward compatible so your old scripts should render correctly. Visual compatibility to vsfiltermod tags can be high without being byte-for-byte identical.

\lua tags of vsfiltermod are not supported in mangetsu. but it should be usable in oborodzuki.

## Shared rules

Before the hundreds of other tags, here are the conventions that show up absolutely everywhere. Otherwise the wiki will sound like I'm saying the same thing eleven times.

## Reusable style defaults and expressions

Use `mangetsu-style` Comment metadata to set extended defaults once per ASS style. Ordinary ASS style values and native defaults are applied first, then extended style metadata, Actor Colorcoding (if applicable), and inline overrides. See [Style Extensions](https://github.com/amanosatosi/libassmod/wiki/Style-Extensions) for supported properties and reset rules.

Numeric expressions let supported tags calculate values from event duration and baseline layout. For example, `\t(10%,-10%,\blur5)` and `\bord($height/20)`. See [Numeric Expressions](https://github.com/amanosatosi/libassmod/wiki/Numeric-Expressions). Percent timing applies to `\t` time arguments, not every numeric tag.

Varying RGB gradients require a compatible RGBA rendering host. Legacy ASS image masks provide solid fallback paint. Modern drawing mode may display as literal path text on older renderers.

## Native multiple-border numbering

Mangetsu has **ten native outline layers**. Layer 1 is the usual ASS `\bord` / `\3c` outline. Layers 2–10 grow *outside* the previous layer.

<img width="595" height="220" alt="image" src="https://github.com/user-attachments/assets/d610a843-4335-4a78-a667-832c3a77554a" />

```ass
{\an5\pos(960,540)\fnArial\b1\fs180\shad0\1c$white\1bs5\1bc$black\2bs5\2bc&HFF80FF&\3bs5\3bc&H802040&\4bs5\4bc&HFFFF00&\5bs5\5bc&H804000&\6bs5\6bc&H00FFFF&\7bs5\7bc&H0080FF&\8bs5\8bc&H000080&\9bs5\9bc$white\10bs5\10bc$black}10 Borders
```


The general form is `\NbSUFFIX`, where `N` is 1–10. Examples:

| Purpose | First border | Second border | Tenth border |
| --- | --- | --- | --- |
| Size | `\1bs` / `\bord` | `\2bs` | `\10bs` |
| Size X/Y | `\1bsx`, `\1bsy` | `\2bsx`, `\2bsy` | `\10bsx`, `\10bsy` |
| Color | `\1bc` / `\3c` | `\2bc` | `\10bc` |
| Alpha | `\1ba` | `\2ba` | `\10ba` |
| Vector gradient color/alpha | `\1bvc` / `\1bva` | `\2bvc` / `\2bva` | `\10bvc` / `\10bva` |
| Mangetsu gradient color/alpha | `\1bgrd` / `\1bga` | `\2bgrd` / `\2bga` | `\10bgrd` / `\10bga` |
| Blur / edge blur | `\1bblur`, `\1bbe` | `\2bblur`, `\2bbe` | `\10bblur`, `\10bbe` |

### Why `\3a` affects all borders on purpose

yeah... this is just mainly for my workflow. i use transparency for in-mind lines/italics instead of using italics(kinda werid in burmese ngl). so when i use multi-border with [Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Colorcoding), i just want things to work out instead of making many styles or names for those. and that why \3a applies to every single borders. \1ba should work for only first border.

```ass
{\3a&H80&}I didn't say that out loud...
{\3a&H80&\2ba&H40&}The second border is different
```

`\3a` sets all text-outline layers at that point. A later `\2ba` can still give the second border its own alpha. It doesn't change the text fill or background-box borders.

## Boxes use their own numbering

A BorderStyle=4 background may have up to ten **box-border** rings. Plus you can call it with `\box1` tag.

<img width="570" height="190" alt="image" src="https://github.com/user-attachments/assets/ebf5972e-7a31-42a0-90f7-ab0a87fd8bbc" />

```ass
{\pos(877.487,578.506)\fs120\b1\bord0\shad0\1c$white\box1\boxp25\4c$black\4a$0\1bbs6\1bbc$white\2bbs6\2bbc&H0000FF&\3bbs6\3bbc&H0080FF&\4bbs6\4bbc&H00FFFF&\5bbs6\5bbc&H00FF00&\6bbs6\6bbc&HFFFF00&\7bbs6\7bbc&HFF0000&\8bbs6\8bbc&HFF00FF&\9bbs6\9bbc$white\10bbs6\10bbc$black}10 Box Borders
```

- `\Nbbs`, `\Nbbc`, `\Nbba`: box-border thickness/color/alpha.
- `\Nbbvc`, `\Nbbva`: box-border vector gradients.
- `\Nbbgrd`, `\Nbbga`: box-border Mangetsu gradients.

`\2bgrd` paints the **second text outline**; `\2bbgrd` paints the **second box ring**. I know, one letter. Welcome to tag design.

## 3 gradient systems

1. `\vc` / `\va`: VSFilterMod-style four-corner gradients.
2. `\grd`, `\1grd`–`\5grd` / `\1gra`–`\5gra`: Mangetsu multistop color and alpha gradients *attached to their rendered target*.
3. `\pgrd`, `\1pgrd`–`\5pgrd`, `\1bpgrd`–`\10bpgrd`: **fixed video-frame color fields** for primary/secondary fill, outlines, shadow/BS4 fill, decorations and native text borders.

<img width="338" height="283" alt="image" src="https://github.com/user-attachments/assets/e891f28b-864e-4eb3-9f54-ee0e952520a0" />

```ass
{\ta2\an7\fs80\b1\bord4\3c$black\1vc(&H0000FF&,&H00FFFF&,&HFF0000&,&HFFFF00&)}Vsfiltermod\Ngradient\N\N{\fs120\b1\bord4\3c$black\1grd(0,&H0000FF&,10%,&H00FFFF&,20%,&H00FF00&,30%,&HFFFF00&,80%,&HFF0000&,&HFF00FF&)}Mangetsu\Ngradient
```

<img width="599" height="141" alt="image" src="https://github.com/user-attachments/assets/501ad876-d56b-49bd-a4ec-b6994b82bbb8" />

```ass
{\an5\pos(960,540)\fs120\b1\bord4\3c$black\1c$white\1pgrd(760,400,1160,680,0,&H0000FF&,&HFF0000&)}Positioned gradient
```

   `\pgrdalpha` is the **alpha counterpart** of positioned gradients: one **fixed video-frame opacity mask** for text and its non-box artwork. It also affects native text borders, shadows, drawings and other eligible painted text, but **not** background boxes or chat panels.

The positioned color fields and opacity mask also work inside `\t(...)`. You can animate the rectangle itself, its angle and its colors or alpha stops. Moving the subtitle doesn't automatically move that rectangle. See [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags).

## Named colors

`$white`, `$shiro`, `$siro`, `$black`, `$kuro`
added because i don't wanna touch mouse again and again for most basic colors.

<img width="541" height="122" alt="image" src="https://github.com/user-attachments/assets/ed6c3de0-7bf9-469f-9f92-a39e7e30782c" />

```ass
{\an7\fs100\1c$white\3c$black}White with black outline\N{\fs100\1c$black\3c$white}Black with white outline
```

## Relative numbers

you can just use relative forms for values for many tags.

```ass
{\fs50\fs-10}Now 40
{\scale75\scale+25}Now 100%
{\frz30\frz~+45}Now 75 degrees
{\pos(500,500)\pos(~+100,~+100)}Moved right 100 and UP 100
```

**Important:** signed properties are different. `\frz-30` means *absolute negative 30*, not “subtract 30.” To subtract from a signed angle, write `\frz~-30`.
using just `~+` or `~-` is reccomended because it just work same for values that can't be negative.

### Relative position follows human directions

For `\pos` and directional relative movement, the sign tells you **which way to move**, not which way the screen's Y coordinate happens to increase.

| Relative value | X movement | Y movement |
| --- | --- | --- |
| `~+100` | Right 100 | **Up** 100 |
| `~-100` | Left 100 | **Down** 100 |

```ass
{\pos(500,500)\pos(~+100,~+100)}Final position: (600,400)
{\pos(500,500)\pos(~-50,~-30)}Final position: (450,530)
```

**Absolute** `\pos(x,y)` still uses normal ASS screen coordinates. Only eligible **relative** operands use directional signs. And no, `~+5` isn't an instruction to make the subtitle go down merely because the screen's Y axis points that way. See [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags) for eligible tags and resets.

## alpha values in just numbers.

you can use `$<number>` for alpha values instead of hexadecimal. so when you want to test out things, you don't need to go to color picker every time.

`$0` = opaque, `$128` = half transparent, `$255` = invisible. without the `$`, `80` and `&H80&` are **hexadecimal** alpha values, not decimal eighty.

<img width="253" height="239" alt="image" src="https://github.com/user-attachments/assets/1ef49380-e5e0-4798-bbc0-6580c63924e9" />

```ass
{\ta5\an7\fs100\alpha$0}Alpha 0\N{\fs100\alpha$64}Alpha 64\N{\fs100\alpha$128}Alpha 128\N{\fs100\alpha$192}Alpha 192
```

## Invisible `\N` inside an override block

Usually `\N` creates a visible line break:

```ass
Hello\NWorld
```

But **inside `{...}`**, `\N` does **not** break tag's value and function. You can use it to separate parts of a long override block for readability:

```ass
{\an5\pos(640,360)\N\bord4\3c&H000000&\N\1grd(90,$white,$black)}SIGN
```

This still renders **one line**. It's especially handy for long KFX or motion-tracking blocks. An editor can choose to display the separators nicely, but `\N` doesn't magically change every editor's layout. Keep a real `\N` **outside** an override block whenever you actually want the subtitle on a new line.

**Next:** [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags) · [Tags Good for Typesetting](https://github.com/amanosatosi/libassmod/wiki/Tags-for-Typesetting) · [Tags Good for KFX](https://github.com/amanosatosi/libassmod/wiki/Tags-for-KFX)
