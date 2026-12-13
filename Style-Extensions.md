# Style Extensions

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags)

Why repeat the same Mangetsu tags on every dialogue line? You can save many of them as defaults for an existing ASS style, without changing the standard `[V4+ Styles]` format.

## Quick start

Put `Comment` events immediately after the `[Events]` format line, before ordinary dialogue or unrelated comments. Set the Effect to `mangetsu-style` and use the Style field to select the existing style.

```ass
[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Comment: 0,0:00:00.00,0:00:00.00,Default,,0,0,0,mangetsu-style,{\furis70\furim(0,3)\2bs3\2bc&H000000&}
Dialogue: 0,0:00:01.00,0:00:04.00,Default,,0,0,0,,<明日|あした>
```

This gives the existing Default style 70% furigana scaling, attachment-relative margins and a second border. The comment is not displayed. Its timestamps, margins, layer and actor do not affect its lifetime. The Effect identifier is case-sensitive. The Style field must match an existing style according to ASS matching rules; unknown styles are ignored. Older renderers ignore these comments.

## Supported properties

| Category | Tags |
| --- | --- |
| Layout | `\fshp`, `\ortho`, `\q`, `\ta`, `\vert`, `\vtype`, `\vdir`, `\vsp`, `\vcolsp` |
| Furigana | `\furi`, `\furis`, `\furisx`, `\furisy`, `\furifsp`, `\furistyle`, `\furim`, `\furiap`, `\furiplaceauto`, `\furichangepos` (older `\furipos` metadata is also read) |
| Native borders | `\Nbs`, `\Nbsx`, `\Nbsy`, `\Nbc`, `\Nba`, `\Nbblur`, `\Nbbe` (N=1–10) |
| Karaoke outline | `\Nbsc` (N=1–10), `\3svc`, `\3sgrd` |
| Box | `\box`, `\boxp`, `\boxpx`, `\boxpy`, `\boxr`, `\Nbbs`, `\Nbbc`, `\Nbba` (N=1–10; unnumbered ring-1 aliases) |
| Decorations | All properties on [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) |
| Gradients | Attached `\grd`/`\Ngrd`/`\Ngra` (N=1–5); four-corner `\vc`/`\Nvc`/`\va`/`\Nva` (N=1–4); positioned `\pgrd`/`\Npgrd` (N=1–5); native `\Nbgrd`/`\Nbga`/`\Nbvc`/`\Nbva`/`\Nbpgrd`; box-ring `\Nbbgrd`/`\Nbbga`/`\Nbbvc`/`\Nbbva`; global `\pgrdalpha` |
| Slides | Global and channel-specific gradient slide widths; `\grdsd` direction |

Ordinary font, font size and standard appearance properties still belong in the ASS style or actor patch. Timing, `\pos`, `\t`, fading, clipping, drawing, karaoke timings, image and pattern paint are not style-metadata properties. Unsupported parenthesized tags are skipped with their contents.

## Precedence and resets

The order is ordinary style and native defaults → extended style metadata → applicable Actor Colorcoding patch → inline tags.

Scalar metadata merges property by property: last valid declaration wins. **Gradient metadata is different:** the first valid source wins for each target's color or alpha independently. Aliases share a slot. Invalid and empty/zero resets do not reserve a gradient slot; solid fallback values do not erase the winning gradient. Inline dialogue still uses the last valid paint source.

`\r` and `\rOtherStyle` restore the applicable style defaults before actor appearance is applied according to its whitelist. Parameterless supported paint/appearance resets restore the effective defaults when configured; some positioned resets require a current positioned source. Bare box-padding tags are no-ops; use `\r` to restore those defaults. Explicit zero values are not the same as inheritance.

Relative metadata values resolve once at loading; supported stored expressions (such as slide widths and decoration properties) evaluate per event. Style and static actor comments may be mixed within the initial contiguous metadata block. See [Numeric Expressions](https://github.com/amanosatosi/libassmod/wiki/Numeric-Expressions) and [Timed Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Timed-Colorcoding).

[Technical reference and host API](https://github.com/amanosatosi/libassmod/blob/3dd75989777746af40eeab793cf37df2a54a2850/docs/style-extensions.md)
