# Layout and Karaoke Updates

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags)

## Independent column groups

`\col1` through `\col10` select independent semantic column groups. `\col0` ends column mode. While active, `|` separates cells and `\N` separates rows; `||` gives an empty cell. Each group's corresponding columns share the widest cell among its currently active dialogue events. Separate groups do not affect each other. A group can resize when a row enters or leaves the frame. Match anchor and `\colsp` if you want the rows of different events to line up.

```ass
{\an7\pos(100,100)\col1}HP|504\NMP|80
{\an7\pos(100,200)\col1}Max HP|800
{\an7\pos(900,100)\col2}Name|Ada\NClass|Mage
```

Column defaults and alignment remain per event. Column mode is off by default; invalid or out-of-range group values preserve current state. Semantic columns ignore karaoke timing.

[Column reference](https://github.com/amanosatosi/libassmod/blob/3dd75989777746af40eeab793cf37df2a54a2850/docs/column-layout.md)

## Asymmetric box padding

```ass
{\box1\boxp(10,20,5,15)}Four independent sides
{\box1\boxp10\boxpx(5,20)}Different horizontal padding
{\box1\boxpy(8,12)}Different vertical padding
```

`\boxp(left,right,top,bottom)` is **not CSS order**. `\boxpx(left,right)` and `\boxpy(top,bottom)` only change the corresponding sides. Scalar syntax (`\boxp10`, `\boxpx10`, `\boxpy10`) remains supported. `\boxp(10)` is not valid. Relative operands are supported and negative results clamp to zero. All operands must be valid before a tuple changes any side. Bare padding tags do nothing; `\r` restores style padding. The box follows the first visible content's canonical event transform and does not change text layout.

[Box reference](https://github.com/amanosatosi/libassmod/blob/3dd75989777746af40eeab793cf37df2a54a2850/docs/box-tags.md)

## Inherited logical-line alignment

`\ta1`–`\ta9` control internal logical-line alignment independently of the external `\an` anchor. Selections persist across `\N` until changed.

```ass
{\ta7}First line\NSecond line\N{\ta3}Third line\NFourth line
```

This produces 7,7,3,3. The first valid explicit `\ta` on a logical line controls that entire line; later tags on the same line set inheritance for the next logical line. `\r` does not erase the selection. Automatic wrapping keeps the logical line's scope. `\ta` inside `\t` is ignored. Initial alignment can be stored in style metadata.

[Alignment reference](https://github.com/amanosatosi/libassmod/blob/3dd75989777746af40eeab793cf37df2a54a2850/docs/text-anchor-alignment.md)

## Waiting karaoke border colors

`\1bsc`–`\10bsc` set the flat waiting color of each native border ring. `\1bsc` aliases `\3sc`. The existing `\3svc` and `\3sgrd` waiting gradient families apply to ring 1 only.

```ass
{\bord3\2bs3\3c&H0000FF&\2bc&H000000&\3sc&HFFFFFF&\2bsc&HFF0000&\kf50}Hello{\kf50} there!
```

Each configured ring uses its ordinary karaoke activation or progressive frontier, inherits its active alpha/alpha gradients and fades, and retains active paint when no waiting color is configured. Waiting colors do not enable absent rings. Lowercase `\ko` still suppresses all waiting outlines; `\kO` hides all waiting paint. Bare waiting-color tags restore inherited values or unset that source. Flat waiting colors and first-ring rich waiting paint can be stored in style metadata; actor patches do not gain waiting-color tags.

## Instant karaoke reveal

`\kO` (capital O) hides a segment completely until its karaoke start, then reveals its full active fill, decorations, borders and shadow instantly. It does not use waiting color or a progressive sweep. The usual karaoke duration and `\kt` timeline apply, and the renderer evaluates visibility from the current timestamp (including seeks). Empty segments advance the clock. Furigana uses the existing karaoke ownership rules.

```ass
{\kO50}First {\kO50}second {\kO50}third
```

[Karaoke paint reference](https://github.com/amanosatosi/libassmod/blob/3dd75989777746af40eeab793cf37df2a54a2850/docs/karaoke-paint.md)
