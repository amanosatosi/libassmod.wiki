# Four-corner Perspective

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags)

Want to fit editable text into a sign without turning it into a drawing? Use `\mpersp`.

```ass
\mpersp(u0,v0,u1,v1,u2,v2,u3,v3)
```

The corner order is top-left, top-right, bottom-right, bottom-left. Coordinates are normalized to the event's logical layout rectangle, not absolute screen pixels. Identity is `(0,0,1,0,1,1,0,1)`.

```ass
{\an5\pos(960,540)\mpersp(0.12,0.02,1.05,0,0.76,0.9,0.23,1)}Editable sign
{\mpersp()\t(0,1600,\mpersp(0.15,0,0.92,0.1,1.1,1,-0.1,0.93))}Animated perspective
```

The renderer recalculates the reference rectangle when the text, font, wrapping, scale or spacing changes. The last valid override applies event-wide, including furigana. `\mpersp()` restores identity; `\r` does not reset the event transform. Eight finite signed decimal values are accepted, including inside `\t`.

Ordinary ASS rotation and `\distort` run before this corner pin; `\distort` retains its bilinear behavior. Borders share the projected geometry. Shadow displacement, blur and gradient sampling retain screen-space semantics; clips still use frame coordinates. Alignment and collision placement use the original layout.

Crossed or unsafe quads, invalid intermediate animation quads and over-budget masks fall back to ordinary geometry for that frame. Chat, scrolling and outline randomization currently use their existing geometry. Advanced independent decorations do not follow this special corner pin.

For editor integration, `ass_get_perspective_layout` can retrieve the reference rectangle and evaluated pins immediately after rendering.

[Technical reference](https://github.com/amanosatosi/libassmod/blob/3dd75989777746af40eeab793cf37df2a54a2850/docs/perspective-tag.md)
