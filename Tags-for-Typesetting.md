# Tags Good for Typesetting

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [Basics (Read First)](https://github.com/amanosatosi/libassmod/wiki/Basics) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags) · [KFX](https://github.com/amanosatosi/libassmod/wiki/Tags-for-KFX) · [Other Stuff](https://github.com/amanosatosi/libassmod/wiki/Other-Stuff) · [Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Colorcoding)

Typesetting is where a subtitle editor starts looking suspiciously like a graphic design app. You just wanted to put a sign on a wall. Now you're drawing three boxes, copying five dialogue events, and fighting the outline every time you change the font.

yeah. no. that's why most of these exist.

This page is **what I'd actually reach for while typesetting**. It isn't a list of every option. If you need every argument and weird reset rule, that's [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags). And yes, a lot of these are good for KFX too.

## Start with BS4 boxes

A rotated sign needs a background that rotates with it. A rounded sign needs rounded corners. Neither should require three separately positioned dialogue events.

```ass
{\an5\pos(640,360)\bs4\boxp16\boxr12\4grd(0,$white,$black)\bbs4\bbgrd(90,$white,$black)\frz20}A SIGN
```

This makes text, a padded rounded background, and a differently painted box border in **one event**.

| Tag | What you'd use it for |
| --- | --- |
| `\bs4` or `\box1` | Turn on the transformed background |
| `\boxp`, `\boxpx`, `\boxpy` | Give the text some breathing room |
| `\boxr` | Round the corners |
| `\4c`, `\4a`, `\4grd`, `\4gra` | Box fill paint |
| `\bbs`, `\bbgrd`, `\2bbs`, `\2bbgrd`, ... | Outward box-border rings |

The box follows the event's geometry, including rotation and supported distortion. **It is still one box for the event**, not one box for every character. If you change individual letters' geometry halfway through, the background uses the first visible part's geometry. That's an actual limitation worth remembering.

Also: `\2bgrd` is the second *text* outline. `\2bbgrd` is the second *box* border. Yes, I managed to make one letter matter this much. 🗿

## Gradients, because plain color isn't always enough

Three gradient systems. Different jobs. And `\pgrdalpha` is the alpha counterpart of positioned gradients, not a fourth system.

| Want to... | Use |
| --- | --- |
| Color four corners | `\vc` / `\va` |
| Have a gradient follow the rendered text | `\grd` / `\1gra` and numbered variants |
| Keep the colors fixed on the video frame | `\pgrd` / `\Npgrd` / `\Nbpgrd` |

```ass
{\1grd(45,&H0000FF&,50%,&H00FF00&,&HFF0000&)}Attached multistop gradient
{\bs4\boxp14\4pgrd(100,100,1100,620,0,$white,$black)}Positioned box color
{\bord4\2bs5\3bs4\pgrdalpha(100,100,1100,620,90,$0,$255)}One fade across the entire text effect
```

`\pgrdalpha` is the positioned system's alpha version for the whole non-box effect: text, outlines, shadows and other eligible ink together.

The difference between attached and positioned gradients is simple. Move text with an attached gradient and the color moves with it. Move text through `\pgrd` and the color field stays where you put it. **Unless you animate the field itself with `\t`, which is supported.** Its rectangle, angle, and stops can all change.

`\pgrdalpha` doesn't fade the BS4 background or chat-bubble background. That's useful when you want the letters to disappear but keep the sign or panel behind them.

## Native borders, finally without duplicate lines

```ass
{\bord2\3c&HFFFFFF&\2bs5\2bc&H404040&\3bs3\3bc&H000000&}Three borders, one event
```

You get **ten outline layers**, each with its own thickness, color, alpha, blur, and gradient options. Extra layers grow outward, not under one another. They can even have their own Polka dots or color cycling.

When you want the complete outline stack to look transparent, `\3a` affects all ten borders. When only one ring should change, use `\Nba`:

```ass
{\3a&H80&\2ba&H20&}Most outlines soft, second outline stronger
```

This is particularly good with [Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Colorcoding), where actor metadata can define the whole stack once. I would rather write one `\3a` than create seventeen almost-identical styles for thought dialogue.

And if you want sharp geometric outlines on signs, try `\bs5`. It changes how active borders are shaped; it doesn't delete the multi-border system.

## Furigana: stop making a second line for every reading

```ass
<明日|あした>また会う
<漢字|かんじ|KANJI>
<shinryuu|ရျှင်းလျှူး|နတ်နဂါး>
```

Base text first, normal furigana second, optional gyaku-furigana third. You can use Japanese, Burmese, and other languages; the feature isn't locked to one writing system.

Some tags you'll probably need:

- `\furis45`: make the reading 45% of the base size.
- `\furim(0,3)`: add distance from the base on its attachment side. See [Furigana Margins](https://github.com/amanosatosi/libassmod/wiki/Furigana-Margins); `\furipos` remains a legacy fallback.
- `\furichangepos0/1/2`: choose how much room the readings reserve between lines.
- `\furistyle2`: fit long readings to the base instead of letting them overhang.
- `\furiplaceauto1`: on exactly two lines, put normal furigana outward.

```ass
{\an8\furichangepos2}<上段|じょうだん>\N<下段|げだん>
```

Mode 0 is my default: try not to move the base text unnecessarily. Mode 2 keeps complete reading bands separated while retaining the original base anchor. Mode 1 is the older placement behavior that can shift the base block.

**Vertical furigana works too.** `\vert1` puts normal reading on the physical right and gyaku-furigana on the physical left. Both run top to bottom. No duplicate manually rotated reading lines.

```ass
{\an5\vert1}<漢字|かんじ|カンジ>\N<世界|せかい>
```

## Curved, vertical, and column text

Three different layout tools. Don't make them do each other's jobs.

### Curved text: `\ct`

```ass
{\an5\pos(960,540)\ctan5\ct(m -400 0 b -250 -180 250 -180 400 0)}CURVED TEXT
```

Text follows a vector path **after normal shaping**. That matters when a glyph cluster contains several marks; the marks shouldn't fly away separately just because you wanted a curved sign.

`\ctan1`–`9` controls the curved block's attachment. `\ctx` and `\cty` move the text along the path and along its normal; these can animate in `\t`. The actual path doesn't morph inside `\t`, and furigana/semantic columns/native scroll combined with curved text use ordinary flat layout.

### Native vertical text: `\vert1`

```ass
{\an5\vert1\vtype1}日本語です。\N「縦書き」
{\an5\vert1\vtype3}မြန်မာနိုင်ငံ
```

`\vtype` chooses the spacing policy, `\vdir` chooses whether new columns go left or right, `\vsp` spaces units, and `\vcolsp` spaces columns. `\N` starts another column. The Japanese, Latin, and Myanmar spacing choices aren't the same, because their writing systems aren't the same.

### Semantic columns: `\col1`–`\col10`

```ass
{\col1}HP|504\NMP|80\NAttack|1200{\col0}
```

The `|` marks columns; `\N` makes a new row. `\colan` aligns a column and `\colsp` adds spacing. Handy for game UI and status screens where you don't want to count spaces manually. **Karaoke timing is ignored** in this mode; use normal text if you need timed syllables.

Each numbered column group shares cell widths across currently active events, independently of other groups. See [Layout and Karaoke Updates](https://github.com/amanosatosi/libassmod/wiki/Layout-and-Karaoke-Updates) for grouped columns, four-sided box padding and persistent line alignment.

## New typesetting tools

- [Modern Drawing](https://github.com/amanosatosi/libassmod/wiki/Modern-Drawing): independent paint components, quadratic curves, arcs, holes and pixel knockouts.
- [Perspective](https://github.com/amanosatosi/libassmod/wiki/Perspective): `\mpersp` pins editable text to four corners.
- [Advanced Decorations](https://github.com/amanosatosi/libassmod/wiki/Advanced-Decorations): independent underline and strikeout thickness, padding, paint, and layers.
- [Gradient Transitions and Contour Gradients](https://github.com/amanosatosi/libassmod/wiki/Gradient-Transitions-and-Contour-Gradients): paint through border thickness or wipe between gradients.

## Motion tracking that doesn't produce 300 dialogue events

This is one of the reasons I kept adding tags even when I said I'd stop.

```ass
{\an5\pos(500,500)\t(0,500,\pos(~+100,~+50))\scale125\clip(m 100 80 l 300 80 300 240 100 240)\clippos(~+20,~+10)}SIGN
```

`\pos` inside `\t` can animate; `\scale` resizes the whole local object; `\clippos` moves the clip without rewriting all its points; `\clips` resizes it. Combine those with editor-side motion metadata and one override block can describe tracking that used to take hundreds of subtitle lines.

And in relative coordinates, **Y `~+` means up**. X `~+` means right. That's intentional. The renderer can handle its own upside-down screen coordinates. See [Basics (Read First)](https://github.com/amanosatosi/libassmod/wiki/Basics).

## Warp it, don't manually drag every corner

Six-value `\distort` came from VSFilterMod. Eight-value `\distort` gives you all four corners, with top-left P0 as the **last pair**. It can also use one shared multiline text rectangle.

```ass
{\an5\wtan8\pos(640,360)\distort(1,-0.2,1.25,1.2,-0.15,1,0.1,0.05)}FIRST\NLONG SECOND LINE
```

`\wtan8` anchors the *top center of the warped block*, not just the first line's original metrics. That saves a ridiculous amount of manual correction with multi-line warped signs.

## Phone chat, scrolling, Polka, and other useful nonsense

**Phone chat:** One dialogue event can describe a conversation instead of a pile of bubbles:

```ass
{\chatmode2\msgtitle(Miku)\msgm(Miku)}|Miku:\NWhere are you?||Still there?||Yurf:\NI'm here|
```

There are explicit `\msg` messages, lazy pipe syntax, and `\ta`-based side selection. You can style the bubbles, set reveal times, and show sent/read marks. See [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags) for the actual controls.

**Native scrolling:** `\scroll` moves measured rows through a viewport; `\scroll0` keeps following content fixed. Good for credits, fake feeds, and messages without making a separate dialogue event for every scroll frame.

```ass
{\an7\scrollsl3\scroll(ue,1500,1,3000,1)}Line 1\NLine 2\NLine 3\NLine 4\N{\scroll0}Fixed footer
```

**Polka:** no, not that ringmaster. Dots inside your text, controlled with `\polc`, `\pols`, `\polsp`, and `\zpol`. Additional text-border layers have `\Nbpc`, `\Nbps`, and `\Nbsp`.

```ass
{\c&HFFFFFF&\polc&HFF80C0&\pols8\polsp20}POLKA
```

**A few smaller ones:** `\5c`/`\5a` color underlines independently, `\fad` can fade to or from a color, `\fsc` is soft glyph scale while `\scale` scales the whole local object, and `$shiro`/`$kuro` save you from reaching for the color picker yet again.

That's the shortlist. If you need exact syntax or want to know which gradients belong to which border, use [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags). For KFX movement tags, go to [Tags Good for KFX](https://github.com/amanosatosi/libassmod/wiki/Tags-for-KFX).
