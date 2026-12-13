# Other Stuff

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [Basics (Read First)](https://github.com/amanosatosi/libassmod/wiki/Basics) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags) · [Typesetting](https://github.com/amanosatosi/libassmod/wiki/Tags-for-Typesetting) · [KFX](https://github.com/amanosatosi/libassmod/wiki/Tags-for-KFX) · [Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Colorcoding)

These are the features I couldn't cleanly put into just Typesetting or KFX. Not because they're less useful. Usually it's the opposite: I use some of this stuff everywhere and then forget which category I put it in. 💀

If a tag is here and also on another page, that is intentional. [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags) has the exact arguments. This page is for finding the good shit without memorizing a hundred names.

## Furigana and gyaku-furigana

This really shouldn't require two subtitle events, complicated templates, and praying that the base text stays in place when the font changes.

```ass
<漢字|かんじ>
<漢字|かんじ|KANJI>
<shinryuu|ရျှင်းလျှူး|နတ်နဂါး>
```

First field is the text, second is normal furigana, third is the optional opposite-side *gyaku-furigana*. Both inherit text appearance without needing separate full-size duplicate lines.

These are the most useful controls:

| Tag | Why you'd use it |
| --- | --- |
| `\furi0` / `\furi1` | Turn automatic furigana parsing off/on |
| `\furisN`, `\furisxN`, `\furisyN` | Reading size, including individual axes |
| `\furifspN` | Space reading glyphs |
| `\furim(x,y)` | Attachment-relative reading margins (recommended) |
| `\furipos(x,y)` | Legacy physical-axis fallback |
| `\furiap0` / `\furiap1` | Extra automatic gap |
| `\furiplaceauto1` | On exactly two visual lines, put normal readings outward |
| `\furichangepos0/1/2` | Choose how much interline space the readings reserve |
| `\furistyle0/1/2` | Overhang or fit long readings |

Mode 0 for `\furichangepos` keeps the base anchor and makes room where readings actually compete. Mode 1 is the older, block-shifting behavior. Mode 2 reserves full bands between lines but **still doesn't move the original base anchor**. That distinction matters when your text is positioned at an exact location.

```ass
{\an8\furichangepos2\furis55}<認|みと>めていた<臆|おく><病|びょう>な<過|か><去|こ>
```

**Vertical furigana is implemented.** With `\vert1`, normal furigana goes on the right, gyaku-furigana on the left, and both advance top to bottom. `\furifsp` adds spacing along Y, and `\furistyle2` can fit a long reading vertically.

```ass
{\vert1}<漢字|かんじ|カンジ>\N<世界|せかい>
```

You can also put `\k` or `\kf` inside the **reading** and have the timing shared with its base. Don't put karaoke tags in the base field and expect two unrelated clocks. The parser intentionally gives the reading the timing authority.

## Ten native text borders

If you want three outlines, make three native outlines. Not three cloned dialogue lines with slightly different `\bord`.

```ass
{\bord2\3c&HFFFFFF&\2bs5\2bc&H555555&\3bs3\3bc&H000000&}Three outline rings
```

Layer 1 is ordinary `\bord`/`\3c`. Layers 2–10 extend outward. Each layer can have its own alpha, attached gradient, four-corner gradient, positioned color gradient, Gaussian blur, Polka paint, and other supported border paint.

The confusing part is the numbering. `\2bs` controls **text outline 2**, while `\2bbs` controls **BS4 background-box ring 2**. Read [Basics (Read First)](https://github.com/amanosatosi/libassmod/wiki/Basics) before trying to memorize all the b's.

### Why `\3a` changes every border

This is intentional and mostly for my own workflow. If character styling comes from [Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Colorcoding) and I want a thought-dialogue line to have transparent outlines, I don't want to type ten alpha tags or create a separate ASS Style.

```ass
{\i1\3a&H80&}I was thinking about that...
{\i1\3a&H80&\2ba&H20&}Only border 2 is stronger
```

`\3a` applies to all text-outline layers. `\1ba`, `\2ba`, and so on are for individual layers. It doesn't change BS4 box rings.

And `\bs5` uses geometric borders if you want sharp-looking outlines instead of the ordinary rounded dilation.

## Extra karaoke stuff

Ordinary `\k`/`\kf`/`\ko` are still there. Mangetsu adds two useful things: **waiting outline paint** and **whole-segment reveal**.

| Tag | Meaning |
| --- | --- |
| `\3sc` | Waiting first-outline solid color |
| `\3svc` | Waiting first-outline four-corner color gradient |
| `\3sgrd` | Waiting first-outline multistop gradient |
| `\kO` | Uppercase O: hide the whole segment before its start |

```ass
{\bord4\3c&HFFFFFF&\3sc&H404040&\k50}WAITING
{\kO40}THIS {\kO40}APPEARS
```

I mostly wanted `\kO` for normal dialogue-style reveals, not just singing. A segment stays completely invisible until its scheduled start, then appears instantly. **Do not confuse `\kO` with `\ko`.** Yes, one uppercase letter changes everything.

Flat waiting colors are available on all ten rings with `\1bsc`–`\10bsc`; ring 1 aliases `\3sc`. Rich waiting gradients remain first-ring-only. See [Layout and Karaoke Updates](https://github.com/amanosatosi/libassmod/wiki/Layout-and-Karaoke-Updates).

## Random outlines and ordinary shaking

```ass
{\rnd30\rndsABC}Randomized outline
{\rndx1\rndy2\rndz3}Different amounts on each axis
```

`\rnd` warps the outline's points. `\rndx`, `\rndy`, and `\rndz` control the axes; `\rnds` is a **hexadecimal** seed. Big amplitudes can have the same cursed-looking behavior as VSFilterMod. That's partly the cost of compatibility.

If you want the **whole subtitle** to shake rather than its outline points, use `\jitter`. Not the same effect.

## Text placement helpers that don't deserve fifty extra lines

| Tag | Use |
| --- | --- |
| `\tan1`–`\tan9` | Change text alignment independently of the `\an` event anchor |
| `\ta1`–`\ta9` | Different alignment for each `\N`-separated logical line |
| `\wtan1`–`\wtan9` | Anchor the final *warped* multiline text |
| `\fshpN` | Add interline spacing |
| `\fsvpN` | Shift glyphs vertically instead of adding line spacing |
| `\xblurN`, `\yblurN` | Blur on X and Y separately |
| `\5c`, `\5a`, `\5grd`, `\5gra` | Independent underline/strikeout color and alpha |

```ass
{\an3\tan7\pos(1000,700)}Left-aligned text, bottom-right anchor
{\an8\ta7}LEFT\N{\ta5}CENTER\N{\ta9}RIGHT
```

`\tan` and `\ta` aren't the same thing. `\tan` affects the overall text alignment; `\ta` controls each logical line. `\wtan` is for the deformed block from `\distort`, including multiple lines.

## More useful defaults and layout controls

See [Style Extensions](https://github.com/amanosatosi/libassmod/wiki/Style-Extensions) for reusable style properties, [Furigana Margins](https://github.com/amanosatosi/libassmod/wiki/Furigana-Margins) for reading placement and [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations) for underline/strikeout geometry. Logical-line `\ta` now persists across subsequent lines until changed; see [Layout and Karaoke Updates](https://github.com/amanosatosi/libassmod/wiki/Layout-and-Karaoke-Updates).

## Some smaller but genuinely useful conveniences

**Named colors.** `$white`, `$shiro`, `$siro`, `$black`, `$kuro` work in supported color arguments. I added them because sometimes I just don't want to open the color picker.

```ass
{\grd(0,$shiro,$kuro)}White to black
```

**Decimal alpha.** `$0` to `$255` are decimal alpha bytes. So `$128` is roughly half transparent; plain `80` is a *hexadecimal* alpha value. Don't mix those up.

**Unicode digits.** `\pos(၆၄၀,၃၆၀)` is a valid way to write numeric coordinates in a supported Unicode digit script. This also helps with many other Mangetsu numeric values.

**Invisible `\N` inside braces.** `Hello{\N}World` is still rendered as one line. Put separators in giant override blocks for readability without creating a real line break. A normal `\N` outside braces still means newline.

**VSFilterMod inline `\lua` is not implemented.** Editor-side Automation scripts generating ASS are a completely different thing.

That's it. No need to make these tags exclusive to one category. If you need to use Polka dots on a karaoke line or furigana on a typeset sign, go ahead. [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags) is the full reference.
