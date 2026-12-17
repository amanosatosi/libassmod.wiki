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

## Furigana: stop making a second line for every reading

<img width="603" height="207" alt="image" src="https://github.com/user-attachments/assets/79eab7ea-e98a-4154-a920-11eb783ac0a3" />


```ass
{\an5\fs120}<明日|あした>また会う <漢字|かんじ|KANJI> <shinryuu|ရျှင်းလျှူး|နတ်နဂါး>
```

Base text first, normal furigana second, optional gyaku-furigana third. You can use Japanese, Burmese, and other languages; the feature isn't locked to one writing system.

Some tags you'll probably need:

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/09538dca-eb8e-469f-9ffe-53aa977b09b6" />

```ass
Dialogue: 0,0:00:00.00,0:00:05.00,Default,,0,0,0,,{\pos(300,188)}\furis function
Dialogue: 0,0:00:00.00,0:00:05.00,Default,,0,0,0,,{\pos(300,363)\fsc70\fn源柔ゴシックXP Bold}\furim function
Dialogue: 0,0:00:00.00,0:00:05.00,Default,,0,0,0,,{\fsc70\fn源柔ゴシックXP Bold\pos(300,537)}\furistyle2 function
Dialogue: 0,0:00:00.00,0:00:05.00,Default,,0,0,0,,{\fn源柔ゴシックXP Bold\fsc70\pos(300,685)}\furiplaceauto1 function
Dialogue: 0,0:00:00.00,0:00:05.00,Default,,0,0,0,,{\fn源柔ゴシックXP Bold\fsc50\pos(1050,685)\furiplaceauto1}<turned|てすと> it\N<on|てすと>
Dialogue: 0,0:00:00.00,0:00:05.00,Default,,0,0,0,,{\pos(915,188)}<normal|futsuu> {\furis70}<bigger|hmm>
Dialogue: 0,0:00:00.00,0:00:05.00,Default,,0,0,0,,{\pos(921,363)\fn源柔ゴシックXP Bold}<普通|normal|futsuu> {\furim(0,-10)}<near|うむ|hmm> {\furim(0,10)}<far|うむ|hmm>
Dialogue: 0,0:00:00.00,0:00:05.00,Default,,0,0,0,,{\fn源柔ゴシックXP Bold\furistyle2\pos(939,537)}<難|むずか>しい {\furistyle1}<難|むずか>しい 
Dialogue: 0,0:00:00.00,0:00:05.00,Default,,0,0,0,,{\fn源柔ゴシックXP Bold\fsc50\pos(816,685)}<turned|てすと> it\N<off|てすと>
Dialogue: 0,0:00:00.00,0:00:05.00,Default,,0,0,0,,{\fn源柔ゴシックXP Bold\fsc50\pos(1050,685)\furiplaceauto1}<turned|てすと> it\N<on|てすと>
```


- `\furis45`: make the reading 45% of the base size.
- `\furim(0,3)`: add distance from the base on its attachment side. See [Furigana Margins](https://github.com/amanosatosi/libassmod/wiki/Furigana-Margins); `\furipos` only works for one size so don't use it anymore.
- `\furichangepos0/1/2`: choose how much room the readings reserve between lines.
- `\furistyle2`: fit long readings to the base instead of letting them overhang.
- `\furiplaceauto1`: on exactly two lines, put normal furigana outward.


<img width="623" height="285" alt="image" src="https://github.com/user-attachments/assets/38fc29d2-3fa6-461e-b117-f6554709f644" />


```ass
Dialogue: 0,0:00:00.00,0:00:11.00,Default,,0,0,0,,{\an2\furichangepos0\pos(328,542)}<testing|てすと> till <the||ざ>\N<end|てすと|てすと>
Dialogue: 0,0:00:00.00,0:00:11.00,Default,,0,0,0,,{\an2\furichangepos1\pos(551.67,542)}<testing|てすと> till <the||ざ>\N<end|てすと|てすと>
Dialogue: 0,0:00:00.00,0:00:11.00,Default,,0,0,0,,{\an2\furichangepos2\pos(818.67,542)}<testing|てすと> till <the||ざ>\N<end|てすと|てすと>
```

Mode 0 is default. try not to move the base text unnecessarily. Mode 2 keeps complete reading bands separated while retaining the original base anchor. Mode 1 is the older placement behavior that can shift the base block.

**Vertical furigana works too.** `\vert1` puts normal reading on the physical right and gyaku-furigana on the physical left. Both run top to bottom. No duplicate manually rotated reading lines.

<img width="189" height="139" alt="image" src="https://github.com/user-attachments/assets/14662053-3161-4f99-b47e-733a0ecb33e3" />


```ass
{\an5\vert1}<漢字|かんじ|カンジ>\N<世界|せかい>
```

## Curved, vertical, and column text

Three different layout tools. Don't make them do each other's jobs.

### Curved text: `\ct`

<img width="244" height="130" alt="image" src="https://github.com/user-attachments/assets/a46ac442-edce-4461-89af-1f063c5177c8" />


```ass
{\an5\pos(960,540)\ctan5\ct(m -400 0 b -250 -180 250 -180 400 0)}CURVED TEXT
```

Text follows a vector path **after normal shaping**. That matters when a glyph cluster contains several marks; the marks shouldn't fly away separately just because you wanted a curved sign.

`\ctan1`–`9` controls the curved block's attachment. `\ctx` and `\cty` move the text along the path and along its normal; these can animate in `\t`. The actual path doesn't morph inside `\t`, and furigana/semantic columns/native scroll combined with curved text use ordinary flat layout.

### Native vertical text: `\vert1`

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/1aea34f8-8306-4f31-b8a2-b869239ed855" />


```ass
Dialogue: 0,0:00:00.00,0:00:11.00,Default,,0,0,0,,{\an5\vert1\pos(680,358.67)}日本語です。\N「縦書き」
Dialogue: 0,0:00:00.00,0:00:11.00,Default,,0,0,0,,{\an5\vert1\pos(430.67,361.33)}မြန်မာစာလဲရတယ်ဟေ့
Dialogue: 0,0:00:00.00,0:00:11.00,Default,,0,0,0,,{\an5\vert1\pos(948,380)}english vertical
```

`\vdir` chooses whether new columns go left or right, `\vsp` spaces units, and `\vcolsp` spaces columns. `\N` starts another column. The Japanese, Latin, and Myanmar spacing choices aren't the same, because their writing systems aren't the same.

### Semantic columns: `\col1`–`\col10`

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/edab7760-0479-4cab-9817-e4ada03d25de" />


```ass
{\an5\fs40\pos(640,300)\col1}\N{\colan5\colsp20}NAME|{\colan5\colsp20}RACE|{\colan5}JOB\NYulius|Human|Spirit Knight\NEmilia|Half-Elf|Spirit User\NClaudia|Human|idol\N\N\N{\colan4\col2}Name|{\colan6}yulius yuukulius\NRace|Human\NJob|Spirit Knight\NLevel|17\NHP|504 / 800\NMP|80 / 120\NCondition|Healthy\N{\col0}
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

<img width="337" height="133" alt="image" src="https://github.com/user-attachments/assets/a9aa8aed-5c86-4400-9efb-b6156cb2f600" />


```ass
{\c&HFFFFFF&\polc&HFF80C0&\pols8\polsp20}POLKA
```

**A few smaller ones:** `\5c`/`\5a` color underlines independently, `\fad` can fade to or from a color, `\fsc` is soft glyph scale while `\scale` scales the whole local object, and `$shiro`/`$kuro` save you from reaching for the color picker yet again.

That's the shortlist. If you need exact syntax or want to know which gradients belong to which border, use [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags). For KFX movement tags, go to [Tags Good for KFX](https://github.com/amanosatosi/libassmod/wiki/Tags-for-KFX).
