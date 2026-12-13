# Gradient Transitions and Contour Gradients

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags)

## Sliding gradients

Normally, `\t` changes a gradient everywhere at once. With `\grds`, the destination paint is revealed progressively across the existing surface instead.

```ass
{\1c&H0000FF&\grds20\t(0,1000,\1grd(45,&HFF0000&,&H00FF00&))}Gradient wipe
```

`\grds20` specifies a 20-script-pixel transition band. `\grds0` gives a sharp edge. Sliding is off by default; `\grdsoff` disables it. A particular channel can override the global setting or inherit it again using empty parentheses (e.g. `\1grds()`). A channel-specific `off` disables only that channel. The transform controls timing and acceleration; a wipe starts with exactly the original paint and ends with exactly the destination paint.

| Slide width tag | Target |
| --- | --- |
| `\grds` | Global default |
| `\Ngrds`, `\Ngras` (N=1–5) | Numbered color and alpha |
| `\Nbgrds`, `\Nbgas` (N=1–10) | Native border color and alpha |
| `\Nbbgrds`, `\Nbbgas` (N=1–10) | Box rings; `\bbgrds`, `\bbgas` alias ring 1 |
| `\Npgrds` (N=1–5), `\Nbpgrds` (N=1–10) | Positioned color; `\pgrds` aliases primary |
| `\pgrdalphas` | Global positioned alpha |
| `\3sgrds`, `\3svcs` | Waiting first outline |
| `\Nvcs`, `\Nvas` (N=1–4) | Four-corner color and alpha; `\vcs`, `\vas` alias primary |
| `\Nbvcs`, `\Nbvas`, `\Nbbvcs`, `\Nbbvas` (N=1–10) | Native and box-ring corner paint; `\bbvcs`, `\bbvas` alias box ring 1 |

Aliases address the same underlying channels. For example `\3grds`, `\1bgrds` and `\1bpgrds` all control first-outline color. Last valid settings at the same specificity win; channel settings override the global setting. `\grds()` clears the global default. Bare channel tags restore inheritance. Widths support numeric expressions. `\r` restores applicable defaults. Inside `\t`, slide settings apply to later paint tags in that scope. Up to 32 overlapping active slides per channel are supported. Sliding needs at least one gradient endpoint: ordinary solid-to-solid transforms remain ordinary interpolation.

## Wipe direction

`\grdsd` separates wipe direction from paint direction. Write the angle directly, not in parentheses.

```ass
{\grds20\grdsd180\1grd(45,$white,$black)\t(0,1000,\1grd(45,$black,$white))}Right-to-left wipe
```

| Direction | Movement |
| --- | --- |
| `0` | Right |
| `90` | Down |
| `180` | Left |
| `270` / `-90` | Up |
| `iso` | Inside out (border only) |
| `osi` | Outside in (border only) |

A bare `\grdsd` restores the applicable default, otherwise automatic gradient-derived direction. Automatic direction uses the destination angle, or the source angle for a solid destination. Corner gradients use the other endpoint's direction or 0°. Each wipe keeps its selected direction. Setting a direction alone does not enable sliding: set a width too.

## Contour gradients

A regular gradient changes color across a surface in a given direction. A contour gradient changes color through the thickness of a border.

- `iso`: inner edge to outer edge.
- `osi`: outer edge to inner edge.

```ass
{\bord12\3grd(iso,$white,&H0000FF&)}Inside out
{\bord12\3grd(osi,$white,&H0000FF&)}Outside in
{\bord6\2bs8\3grd(iso,$white,$black)\2bgrd(osi,$white,&HFF0000&)}Independent rings
{\bord12\3grds0\grdsdiso\3grd(0,$white,$black)\t(0,1000,\3grd(iso,&H0000FF&,$white))}Contour wipe
```

Supported directions: `\3grd`, `\3gra`, `\Nbgrd`, `\Nbga`, `\Nbpgrd` (including `\3pgrd` alias), `\3sgrd`, `\Nbbgrd`, `\Nbbga` (including unnumbered ring-1 aliases). N=1–10. Each ring has its own contour, including edges of holes. Color and alpha may use different directions. Positioned border gradients affect only their specified rectangle. Four-corner gradients still take corner values; contour keywords are not general fill angles.

For contour wipes, the band spans ring thickness and is measured in script pixels scaled by the frame's vertical script scale. A sharp wipe reveals the same normalized fraction of each selected ring. `\grdsd` may override a contour paint's wipe with a numeric direction, or vice versa. Non-border channels retain numeric/automatic directions.

Thin or foreshortened rings can display less of the ramp at pixel resolution; zero-size rings have no paint surface. Oversized/unavailable contour fields fall back to solid paint. Varying RGB requires RGBA output. Legacy masks only provide solid fallback.

[Technical reference](https://github.com/amanosatosi/libassmod/blob/3dd75989777746af40eeab793cf37df2a54a2850/docs/gradient-support.md)
