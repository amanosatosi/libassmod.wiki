# Furigana Margins

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags)

Use `\furim(x,y)` for new furigana positioning. Unlike the older physical offset `\furipos`, the margin follows the actual side on which the reading is attached.

| Reading attachment | Positive X | Positive Y |
| --- | --- | --- |
| Above horizontal text | Right | Up |
| Below horizontal text | Right | Down |
| Right of vertical text | Down | Right |
| Left of vertical text | Down | Left |

X is along the reading axis. Y is distance away from the base. Negative Y can overlap the base. Paired normal/reverse readings interpret Y separately.

```ass
{\furi1\furim(0,5)}<明日|あした>
{\furi1\furim(2.5,-1)}<明日|あした>
{\furi1\furim(0,0)\t(0,1000,\furim(0,8))}<明日|あした>
```

Values are script units, scaled along the corresponding physical axes by the base text's scale. Fractions, expressions, relative operands and animation are supported. Neighboring readings on the same side retain along-axis clearance; this can widen the base text spacing. The margin is applied after automatic attachment, not instead of it.

## What happens to `\furipos`?

It still works for compatibility. Its X axis is right and Y axis up, regardless of reading orientation. It suppresses the additional automatic gap and can overlap/cross the base. Explicit `\furim` wins over `\furipos` in either order, including explicit `\furim(0,0)` and style-inherited margins. `\furim()` restores the style's margin and whether it was explicitly set; it can expose a physical offset again if the style leaves margins implicit. `\furipos()` restores the position fallback; `\r` restores style defaults. Each group captures its applicable settings.

`\furiap` still controls the additional automatic gap (normally 4% of base size), not the attachment side. `\furiplaceauto1` attaches ordinary readings outward for exactly two laid-out horizontal lines; the reverse reading goes on the opposite side. Margins follow the resulting side.

For new style/editor settings, use `\furim`. Do not blindly convert old `\furipos` numbers: the axes and placement rules differ.

[Technical reference](https://github.com/amanosatosi/libassmod/blob/3dd75989777746af40eeab793cf37df2a54a2850/docs/furigana-extension.md)
