# Advanced Underline and Strikethrough

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags)

Underlines and strikethroughs do not have to look like the ones your font provides. Mangetsu lets you style them independently, including thickness, color, rounded ends and borders.

Enable the actual decoration with `\u1` or `\s1`. Setting its appearance does not enable it.

## Extend across lines

`\ule1` extends enabled underlines to the common horizontal bounds of the laid-out lines. `\sle1` does the same for strikeout. Use `0` to turn the corresponding extension off.

```ass
{\an7\u1\ule1}Name: Ada\NOccupation: Adventurer\NAge: 24
```

The extension follows shaping, wrapping and column positioning. It preserves gaps where decorations are disabled, does not decorate empty lines, and does not alter text or box layout. Each line edge must have the decoration and extension enabled for that edge to extend.

## All decoration properties

| Underline | Strikethrough | Meaning |
| --- | --- | --- |
| `\ule` | `\sle` | Extend to common horizontal bounds (0/1) |
| `\ut` | `\st` | Thickness: script units or percentage of font thickness |
| `\uy` | `\sy` | Signed offset from font-defined center; positive is down |
| `\upad` | `\spad` | Signed scalar or `(left,right)` end padding; positive extends, negative trims |
| `\urnd` | `\srnd` | Nonnegative corner radius |
| `\uc` | `\sc` | Independent fill color |
| `\ua` | `\sa` | Independent fill alpha |
| `\ugrd` | `\sgrd` | Attached multistop fill gradient |
| `\ubord` | `\sbord` | Border size; explicit size replaces inherited stack with first border |
| `\ubc` | `\sbc` | First border color |
| `\uba` | `\sba` | First border alpha |
| `\ushad` | `\sshad` | Signed diagonal shadow distance |
| `\ublur` | `\sblur` | Gaussian blur |
| `\usep` | `\ssep` | Separate outline from glyphs (0/1) |
| `\ulayer` | `\slayer` | 0 = default, 1 = behind, 2 = in front |

```ass
{\u1\ut200%\uy4\upad(5,15)\urnd3\uc&HFFFFFF&\ubord2\ubc&HFF0000&}Rounded underline
{\s1\st4\sc&H0000FF&\sbord0\slayer2}Original price: $50
{\u1\ut5\ugrd(0,&HFF0000&,&H00FFFF&)\ubord0}Gradient underline
```

An underline defaults to the background plane; a strikethrough defaults to the foreground plane when independently rendered. The unmodified legacy decoration path remains available. Each band is continuous across compatible glyphs, with padding at its ends, not after every letter. Radius clamps to half the width or height. A font, geometry, transform or line change may start a new band.

## Inheritance and animation

Without independent paint, decorations inherit `\5c`/`\5a`/`\5grd`/`\5gra` as applicable, then text paint. Color and alpha inherit separately. Border, shadow and blur inherit from the text unless explicitly overridden. `\ubord0` removes the underline border; a bare `\ubord` restores the style setting or inheritance. Other properties follow the same style-reset principle. `\r` and `\rStyle` restore style defaults.

All 30 tags in the table can be stored in `mangetsu-style` metadata. Ordinary style Underline and StrikeOut still control whether they begin enabled.

```ass
{\u1\ut100%\t(0,1000,\ut4\uy5\uc&H00FFFF&)}Animated decoration
```

Numeric geometry, color, alpha, gradient, border, blur and shadow can animate. `\usep`/`\ssep` and `\ulayer`/`\slayer` are ignored inside `\t`; `\ule`/`\sle` retain discrete behavior. Expressions and relative numbers work on supported numeric operands. Independent bands currently apply to horizontal base text, not native vertical text or furigana readings; they do not follow the special corner pin. RGBA is needed for varying RGB paint.

[Technical reference](https://github.com/amanosatosi/libassmod/blob/3dd75989777746af40eeab793cf37df2a54a2850/docs/extended-decorations.md)
