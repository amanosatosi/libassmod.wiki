# Colorcoding

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [Basics (Read First)](https://github.com/amanosatosi/libassmod/wiki/Basics) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags) · [Other Stuff](https://github.com/amanosatosi/libassmod/wiki/Other-Stuff)

you know what's annoying? making the same border settings for every single dialogue line. or making twenty Styles just because one character needs a different border. or copying the whole multiborder tag block and then realizing you forgot to change one line.

yeah. i don't wanna do that anymore.

So this is **actor colorcoding**. It uses the normal ASS `Name` / Actor field to choose appearance settings you've defined once at the top of the subtitle script.

## What problem it solves

Say Miku has three borders. That's her normal appearance. Then a line is an inner thought and I want the borders softer.

```ass
{\i1\3a&H80&}I wonder if they noticed...
```

That's it. `\3a` affects all native text borders, intentionally. If you want to change only border 2, `\2ba` does that. I don't want to create another Style or type `\1ba`, `\2ba`, `\3ba`, ... every time somebody has a thought. This is the entire reason I made `\3a` behave that way.

## Put the defaults at the start of [Events]

For static Mangetsu Colorcoding, use actual **Comment** events. For timed appearances, use the separate Dialogue carrier syntax described in [Timed Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Timed-Colorcoding). The block goes straight after `Format:` in `[Events]`:

```ass
[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Comment: 0,0:00:00.00,9:59:59.99,Default,Miku,0,0,0,mangetsu-colorcoding,{\bord2\3c&HFFFFFF&\2bs4\2bc&H333333&\3bs2\3bc&H000000&}
Dialogue: 0,0:00:01.00,0:00:03.00,Default,Miku,0,0,0,,Hello.
Dialogue: 0,0:00:03.00,0:00:05.00,Default,Miku,0,0,0,,{\i1\3a&H80&}This is just a thought.
```

The first line defines Miku's three borders. The two Dialogue events use those defaults from their `Name` field. The second line only changes what it actually needs.

The important details:

- **Event type:** `Comment`.
- **Effect:** `mangetsu-colorcoding`.
- **Name:** the actor whose appearance you're defining.
- **Text:** the appearance tags in `{...}`.
- **Placement:** contiguous at the *top* of `[Events]`. The block can also include `mangetsu-style` Comments and supported Dialogue carriers. The first ordinary event ends the initial metadata block.

Yes, `Comment` events are normally ignored for rendering. That's useful here: old players don't suddenly render the metadata as visible dialogue.

## Actor data changes only the things you specify

The actor block is a **sparse appearance override**, not a full copy of an ASS Style. If you only set text color and two borders, the existing Style still supplies everything else.

```ass
Comment: 0,0:00:00.00,9:59:59.99,Default,Nene,0,0,0,mangetsu-colorcoding,{\fs42\1c&HFFB6D9&\3c&H7A2E50&}
Comment: 0,0:00:00.00,9:59:59.99,Default,Miku,0,0,0,mangetsu-colorcoding,{\1grd(0,$white,&HFF0000&)\2bs4\2bgrd(90,$black,$white)}
```

Font, font size, colors, alpha, outlines, shadows, native borders, gradients, and the supported chat appearance defaults make sense here.

Motion tracking, karaoke timing, clips, or instructions to actually create chat messages? **No.** This system is for appearance. Those tags belong on the Dialogue event that uses them.

If you define the same actor more than once at the top, the later actor definition replaces the earlier one. So don't expect separate Comment blocks to accumulate forever.

## Style whitelist: `mangetsu-colorcode-applied-styles`

Sometimes you want actor defaults on one Style but not another. Or you want to use `\rOtherStyle` without accidentally wiping your actor's own color settings.

The special metadata actor name `mangetsu-colorcode-applied-styles` holds a list of Styles:

```ass
[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Comment: 0,0:00:00.00,9:59:59.99,Default,mangetsu-colorcode-applied-styles,0,0,0,mangetsu-colorcoding,{Default}{Alt}
Comment: 0,0:00:00.00,9:59:59.99,Default,Miku,0,0,0,mangetsu-colorcoding,{\bord2\3c&HFFFFFF&\2bs4\2bc&H333333&}
```

With that list, actor colorcoding is reapplied when the active Style is **Default** or **Alt**, including supported `\rStyleName` changes. Other Styles keep their own appearance.

Without the whitelist, actor defaults apply at the event start and after bare `\r`, while explicit `\rStyleName` acts as an escape from the actor defaults.

The Style names in the whitelist are literal ASS Style names, not tags you need to render. Keep the `Format:` and column order consistent with your actual `[Events]` section.

## The multiborder alpha thing one more time

I know I keep saying this. But this is one of the places where the feature actually becomes useful.

```ass
Dialogue: 0,0:00:05.00,0:00:07.00,Default,Miku,0,0,0,,{\3a&H80&}All the outlines get softer.
Dialogue: 0,0:00:07.00,0:00:09.00,Default,Miku,0,0,0,,{\3a&H80&\2ba&H20&}Except border two.
```

You don't have to repeat the border sizes or colors, because those came from Miku's metadata. `\3a` only affects **text outlines**, not BS4 box-border rings or the text fill. Use `\1a` if you also want the actual letters transparent.

## Timed appearances and extended styles

A character can change colors while the same dialogue is visible. [Timed Colorcoding](https://github.com/amanosatosi/libassmod/wiki/Timed-Colorcoding) explains timed Dialogue carriers, source-order precedence and style whitelists. [Style Extensions](https://github.com/amanosatosi/libassmod/wiki/Style-Extensions) explains how to set extended defaults on an existing ASS style before applying the actor patch. Inline overrides still win for the properties they specify.

## One practical warning

Your actor metadata is part of the ASS file. Some conversions remove Comment events. If those comments disappear, the defaults disappear too. Keep the original ASS and check the file after exporting or converting it.

And that's Colorcoding. One place to change a character's appearance instead of editing a hundred dialogue lines. That's the point.

**Next:** [Basics (Read First)](https://github.com/amanosatosi/libassmod/wiki/Basics) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags) · [Tags Good for Typesetting](https://github.com/amanosatosi/libassmod/wiki/Tags-for-Typesetting)
