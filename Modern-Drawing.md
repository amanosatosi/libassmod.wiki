# Modern Drawing

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags)

If you have ever tried to make several differently colored shapes in one ASS event, you probably know how awkward `\p` can be. Mangetsu has a separate drawing mode for that.

## Starting and ending a drawing

`\draw1` starts a modern drawing group. `\draw0` returns to text. Coordinates are script-resolution units and can be fractional (1/64-unit precision). A positive `\p` switches to legacy drawing mode instead. `\p0` ends legacy drawing, not modern drawing. These mode switches are not animated through `\t`.

```ass
{\an7\pos(200,200)\draw1\bord0\shad0\c&H0000FF&}m 0 0 l 200 0 200 100 0 100{\c&HFFFFFF&}m 50 25 l 150 25 150 75 50 75{\draw0}
```

One event, two differently colored components. Both share the same coordinate system. An override block starts a new paint component: start its path with a fresh move. Each component paints its shadow, borders and fill before the next component. `\an` anchors the combined geometry after hole subtraction, not the paint's shadow or blur. `\pos`, `\move`, scale and rotation work on the group.

## Drawing commands

| Normal | Hole | Knockout | Arguments |
| --- | --- | --- | --- |
| `m` | `hm` | `km` | `x y` — start contour, closing previous contour |
| `n` | `hn` | `kn` | `x y` — move pen without forcing closure within the same operation |
| `l` | `hl` | `kl` | `x y` — line endpoint |
| `b` | `hb` | `kb` | `cx1 cy1 cx2 cy2 x y` — cubic Bézier |
| `q` | `hq` | `kq` | `cx cy x y` — quadratic Bézier |
| `a` | `ha` | `ka` | `rx ry rotation large-arc sweep x y` — elliptical arc |
| `s` | `hs` | `ks` | `x1 y1 x2 y2 x3 y3` — start B-spline |
| `p` | `hp` | `kp` | `x y` — extend B-spline |
| `c` | `hc` | `kc` | Close B-spline |

Coordinates are space-separated. Moves and curves support repeated parameter groups. A change of operation needs its own prefixed move. The active contour closes at the end of the component; there is no `z` command.

Arc rotation is in degrees. The two flags are 0 or 1, following SVG endpoint-arc semantics. Zero radii give a straight line; coincident endpoints omit the arc. Radii too small to connect the endpoints are enlarged as necessary.

```ass
{\draw1\bord2}m 0 0 q 100 -80 200 0 l 200 100 0 100{\draw0}
{\draw1\bord2}m 0 50 a 50 50 0 0 1 100 50 a 50 50 0 0 1 0 50{\draw0}
```

## Holes vs knockouts

A hole (`h` prefix) subtracts geometry before borders, shadows and blur are generated. A knockout (`k` prefix) cuts the already rendered component. That means a hole gets an inner border; a knockout does not.

```ass
{\draw1\bord3\shad4}m 0 0 l 200 0 200 100 0 100 hm 50 25 hl 150 25 150 75 50 75{\draw0}
{\draw1\bord3\shad4}m 0 0 l 200 0 200 100 0 100 km 50 25 kl 150 25 150 75 50 75{\draw0}
```

Both operations affect only their own paint component. They do not erase other events or the video. Repeat the cut in each component if necessary. Holes are subtracted regardless of winding direction.

## Vector clips

Additive `q` and `a` also work in vector `\clip` and `\iclip`, including scaled vector clips. The hole/knockout command families are modern-drawing commands, not a general extension to clip syntax.

## Compatibility

Old renderers may display modern path data as literal text. Use a compatible renderer or provide a legacy track. RGBA rendering is needed for varying RGB paint. SVG documents, named objects, primitive shapes and explicit `z` closure are not implemented. Extremely complex paths are bounded: 1 MiB per component, 65,536 generated points; Boolean paths have additional 8,192-point and 32 MiB tessellation limits.

[Technical reference and examples](https://github.com/amanosatosi/libassmod/blob/3dd75989777746af40eeab793cf37df2a54a2850/docs/modern-drawing.md)
