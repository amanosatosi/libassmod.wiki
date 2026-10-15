# Mangetsu

`libassmod` aratame, `mangetsu` was first ment to be adding vsfiltermod tags into libass and make them render them good enough 24 frames per second instead of normal vsfiltermod's 1 frame per sometime.

but after realizing that the bs4 is actually useful for typesetting, i made new encoder to use with libassmod and then new features i would love to have and.... this list is what happened when my brain can't stop making new tags to fix the problems i face so many times. currently, it should have been stopped.

i use this everyday too.

what problems could mangetsu solve? look at this example.

\pos in \t, \clippos, \scale, relative numbers.
All of them seem just simple tags. But when you combine all of them, applying motion tracking in just one tag block became real. When after that happen, you can add some metadata into editor app and boom. Just one `{motion tracking}` block. Looks clean in editor app. Don't need to scroll for multi hundred lines. Plus because it's relative numbers, you can just move around it and it'll still move same.

Because it's in one block, change font. Change size. Change text. Add colors. Gradient. Anything even after motion tracking is applied. you can copy and paste to other lines as well.

## Where to go

| Page | What it's for |
| --- | --- |
| **[[Basics (Read First)|Basics]]** | Please read this first. Shared syntax, numbered borders, gradients, alpha, and the rules I don't want to repeat 200 times. |
| **[[All Tags|All-Tags]]** | **Every implemented tag in one big reference.** Syntax, examples, what it does, and important limitations. |
| **[[Tags Good for Typesetting|Tags-for-Typesetting]]** | Signs, boxes, gradients, curves, vertical/column layouts, phone UI, motion tracking, and other typesetting painkillers. |
| **[[Tags Good for KFX|Tags-for-KFX]]** | Mainly inherited from VSFilterMod: movement, transforms, images, blending. Plus Mangetsu's extra KFX toys. |
| **[[Other Stuff|Other-Stuff]]** | Features that don't fit neatly in those two lists. Furigana, native multiborders, karaoke extras, random outlines, and more. |
| **[[Colorcoding]]** | Actor-based appearance defaults: stop copying every character's border settings into every dialogue line. |

**Yes, things can appear in more than one recommendation page.** gradient for example. it is very useful for both typesetting and kfx. These are *shortcuts*, not exclusive feature categories. If you want the full details, go to [[All Tags|All-Tags]].

## Why bother?

```ass
{\an5\pos(640,360)\bs4\boxp16\boxr12\4grd(0,&H0000FF&,&HFF0000&)\bbs4\bbgrd(90,$white,$black)\1grd(90,$white,$black)}M A N G E T S U
```

Text gradient. Gradient box. Rounded corners. Independently painted box border. **One dialogue event.**

## Source and status

This wiki follows the [Mangetsu branch](https://github.com/amanosatosi/libassmod/tree/mangetsu). It explains the tags you can actually use in subtitles, not how the renderer is programmed. Features can still have limitations, so check an individual tag's notes before using unusual combinations. The [repository's `docs/` folder](https://github.com/amanosatosi/libassmod/tree/mangetsu/docs) is there for anyone who wants the technical details.

The format takes inspiration from [VSFilterMod's New Tags wiki](https://github.com/computerfan/VSFilterMod/wiki/New-Tags): one big All Tags page, with shorter guides for finding the useful bits.
