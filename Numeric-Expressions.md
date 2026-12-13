# Numeric Expressions

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags)

You do not always need an Automation script just to calculate a number. Mangetsu can evaluate arithmetic directly in supported override tags.

## Timing

```ass
{\t(10%,-10%,\blur5)}Hello!
{\t($start+500,$end-500,\fscx150)}Hello!
```

The first example starts at 10% of the event and finishes at 90%. It works for different event durations without editing the numbers. A complete negative percentage such as `-10%` counts backward from the end. Inside arithmetic, `(-10%)` means ordinary negative 10% of duration. Percentages of duration are specific to `\t` time arguments, not every tag.

| Variable | Meaning |
| --- | --- |
| `$start` | 0 ms (event-local) |
| `$mid` | Half the event duration |
| `$end`, `$dur` | Event duration in ms |
| `$width`, `$height` | Baseline layout width and height |
| `$left`, `$right`, `$center` | Horizontal bounds and center |
| `$top`, `$bottom`, `$middle` | Vertical bounds and center |

Geometry variables use script coordinates (right and down are positive). The baseline is measured at event start, using static tags and inherited defaults, before collision displacement, clips, stroke and shadow expansion, and ordinary projected glyph rotation. Expressions and transforms do not recursively change that baseline. Furigana and supported drawings/layouts contribute their layout bounds. Chat and native scrolling do not currently supply geometry variables.

## Arithmetic

Use `+`, `-`, `*`, `/` and parentheses. Multiplication and division precede addition and subtraction. Scalar expressions need parentheses, for example `\bord($height/20)`. Explicit relative prefixes `~+` and `~-` work on supported arguments; ordinary signed literals retain their existing tag semantics.

```ass
{\bord($height/20)}Border based on text height
{\clip($left-10,$top-10,$right+10,$bottom+10)}Automatic clip
{\grds($width/4)\1c&HFFFFFF&\t(0%,100%,\1grd(0,&HFFFFFF&,&HFF0000&))}Reusable gradient wipe
```

Supported operands include `\t` times/acceleration, `\move`, `\pos`, `\org`, rectangular clips, scalar typography and effects, numbered border sizes/blur, box padding and radius, slide widths, stop-gradient angles and stop offsets, positioned gradient coordinates, furigana margins and advanced decoration numeric properties. For example `($dur/60)%` is a 50% gradient stop on a 3-second event. A decoration thickness such as `\ut((100+50)%)` means 150% of font thickness, not duration.

This is arithmetic, not Lua. There are no loops, functions or conditional statements. Discrete modes, karaoke times, vector drawing commands, color/alpha tokens and ordinary ASS style-table fields retain their original grammar. Invalid expressions preserve the previous value. The expression evaluator has limits (256 bytes, 64 instructions, 16 grouping/unary levels; ordinary results within ±1,000,000 before tag-specific validation).

## Reuse in styles

Supported metadata expression properties are evaluated per event, so a reusable style can contain a slide width like `\grds($height/2)` or an advanced decoration expression. Do not assume every inline expression is supported in style metadata. See [Style Extensions](https://github.com/amanosatosi/libassmod/wiki/Style-Extensions).

[Technical reference](https://github.com/amanosatosi/libassmod/blob/3dd75989777746af40eeab793cf37df2a54a2850/docs/expression-variables.md)
