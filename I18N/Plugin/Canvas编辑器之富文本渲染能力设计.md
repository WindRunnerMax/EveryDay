# Canvas Editor: Rich Text Rendering Capability Design

Previously, based on the lightweight `DOM` we designed with `Canvas`, we implemented the selected drawing and drag multi-selection interaction scheme. Now let's talk about the scheme for rendering rich text content on `Canvas`, focusing mainly on the structure of rich text rendering and the style drawing scheme.

* Online Editor: <https://windrunnermax.github.io/CanvasEditor>
* Open Source Repository: <https://github.com/WindRunnerMax/CanvasEditor>

<details>
<summary><strong>Canvas Resume Editor Project Series</strong></summary>

* [Juejin Keeps Recommending Canvas, So I Learned Canvas and Made a Resume Editor](./基于Canvas构建简历编辑器.md)
* [Canvas Resume Editor #2 - Data Structures and History (undo/redo)](./Canvas编辑器之数据结构设计.md)
* [Canvas Resume Editor #3 - What Data is Actually in My Clipboard](./Canvas编辑器之剪贴板数据处理.md)
* [Canvas Resume Editor #4 - Graphic Drawing and State Management (Lightweight DOM)](./Canvas编辑器之图形状态管理.md)
* [Canvas Resume Editor #5 - Monorepo + Rspack Project Practice](./Canvas编辑器之Rspack工程实践.md)
* [Canvas Resume Editor #6 - Hierarchical Rendering and Event Management Design](./Canvas编辑器之层级渲染事件管理.md)
* [Canvas Resume Editor #7 - Selected Drawing and Drag Multi-Selection Interaction Scheme](./Canvas编辑器之选中绘制交互方案.md)
* [Canvas Resume Editor #8 - Rich Text Layout Structure and Style Drawing Scheme](./Canvas编辑器之富文本渲染能力设计.md)

</details>

## Overview
Drawing text on `Canvas` is a complex matter, because text drawing requires fully controlling the layout by yourself, including font, font size, color, alignment, etc. This essentially means rewriting the browser's text drawing engine. In fact, you can tell this from the `API` — the `TextMetrics` object returned by the `measureText` method has `12` parameters.

Actually, with the help of `AI`, we can finish this very quickly, but having it teach me the whole thing thoroughly is somewhat difficult. It took me quite a while to understand the issues related to font rendering. So for this text rendering, it's still worth taking some notes. Of course, for now it's enough to just make a brief record.

Besides implementing rich text rendering in the resume editor, there is also a simplified example here:

- <https://github.com/WindRunnerMax/webpack-env/tree/master/packages/canvas-rich-text>

## Structure Calculation
When drawing text based on `DOM`, the browser can directly compute the text layout information from the `DOM` structure, including font, font size, color, alignment, etc. But when drawing text on `Canvas`, you need to compute the text layout information drawn on `Canvas` yourself, which is the core of implementing a text rendering engine.

`Canvas` is actually a relatively low-level interface exposed by the browser, and its `API` is very simple, so you need to combine the `API`s yourself to achieve complex text rendering effects. Low encapsulation means high freedom. The `Canvas 2D` drawing engine used by `Chrome` is `Skia`, which you can also take a brief look at.

The text layout mode implemented by the browser's `DOM` is still widely accepted, so drawing something similar to `DOM` content in the editor we implement is quite reasonable. In the browser, there is a `vertical-align` property used to control the vertical alignment of inline boxes, and its behavior is similar to the `CanvasTextBaseline` property on `Canvas`. The approximate correspondence is as follows:

| `CSS vertical-align` | `Canvas textBaseline` | Description |
|---|---|---|
| `baseline` (default) | `alphabetic` (default) | Both anchor to the letter baseline, the closest match |
| `middle` | `middle` | Semantically consistent, implementation differs |
| `top` | `top` | Approximate, but `CSS`'s `top` is the top of the line box, while `Canvas`'s is the top of the `em` box |
| `bottom` | `bottom` | Same as above, `CSS` is the bottom of the line box, `Canvas` is the bottom of the `em` box |
| `text-top` | `top` | Approximate, the top of the font ascender |
| `text-bottom` | `bottom` | Approximate, the bottom of the font descender |
| `sub` / `super` | None | No correspondence, need to manually `fillText` with an offset |
| `length` / `%` | No direct correspondence | Control manually with the `y` coordinate |

It should be noted that, because `CSS` is a box model, and `vertical` only applies to the inline model, it essentially places the text inside a line box and then aligns this box to the line baseline. The line itself has a zero-width `strut`, which is the common baseline of that line. The baseline positions of other texts are all calculated relative to the line baseline, and the line baseline in most cases is the `baseline` value.

```
Top of line box ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄
        │   ┌────────┐   ┌────────┐
        │   │        │   │        │
        │   │        │   │        │
  [strut]   │  base  │   │  mid - │ ── This position will actually align to the baseline (moves down)
        │   │        │   │        │
------------------------------------------  Baseline
        │   └────────┘   └────────┘
Bottom of line box ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄
```

By default, the `vertical-align` property of `DOM` layout in the browser is `baseline`, corresponding to the `TextBaseline` property implemented by `Canvas` as `alphabetic`. `alphabetic` is the default baseline, anchored on the baseline at the bottom of letters, and is the standard reference for Latin text layout.

You need to understand this baseline. Theoretically, a single line of content needs a unified line baseline. Mainly because text is not just a rectangle — letters have varying heights: `b` rises up, `g` dips down, `x` only occupies the middle section. Only a single baseline shared by all letters can make a line of text line up neatly in a straight line, so typesetting uses the baseline rather than rectangle positioning.

```
---------------------  ← top of em box / near ascender
#   #
#   #  #####
#####  #   #
#   #  #   #
#   #  #####
           # --------  ← alphabetic baseline
       #####
---------------------  ← bottom of em box / descender
```

The baseline is the visual alignment line. For example, the `g` character extends below the baseline, and the alignment position should be above the little tail of the `g` character. So measuring text requires `ascent` and `descent` to calculate the rendered `y` position, that is, you need to calculate the half leading `line-gap` at both ends of the line height and the `y` offset of the `fillText` method.

- `halfLeading = (lineHeight - ascent - descent) / 2`
- `y = yTop + halfLeading + ascent`

Therefore, here we need to calculate the data to prepare based on `TextMetrics`, including the position of each text node itself as a `Token`, and the content of the structural line as a `LineBox`. Note that these are not paragraph lines divided by `\n`, but the structural lines that can actually be rendered.

```js
type Token = {
  char: string;
  attrs?: AttributeMap;
  metrics: TextMetrics;
  font: string;
};

type LineBox = {
  tokens: Token[];
  spacing?: number;
  maxFontSize: number;
  maxMetrics?: TextMetrics;
};
```

When calculating text positions, the metrics of a `Token` are usually calculated from the text's `font-style`, `font-weight`, `font-size`, and `font-family` properties, and you need to set these up first before calculating. Since measuring has some cost, it's necessary to cache glyph measurements, and caching directly by character has a higher cache hit rate.

```js
// Measure the text matrix and cache it
const font = getFontKey(text.attrs);
font !== ctx.font && (ctx.font = font);
const fontKey = `${font}-${text.char}`;
const metric = CACHE[fontKey] || ctx.measureText(text.char);
CACHE[fontKey] = metric;
```

What needs attention is that the line height of the structural line is preset, calculated according to the largest font size in the line and the line height multiplier. The actual alignment position is not in the form of `middle` — that is, when multiple fonts are mixed, not all content should be center-aligned. So the baseline position of the line must be determined by the position of the largest font, hence `maxMetrics` needs to be kept.

```js
// Record the maximum font size and text matrix
const fontSize = getFontSize(text.attrs);
if (current.maxFontSize < fontSize) {
  current.maxFontSize = fontSize;
  current.maxMetrics = metric;
}
```

In addition, note that because there are gaps between texts, the entire line content may not exactly fill the line height, so you need to calculate, based on `width`, the gap positions that can be allocated between each `Token`. However, this situation needs to be judged — if the line content is not a line wrap but an actual `\n`, then no gaps should be added.

```js
if (!eol) {
    // Calculate the remaining width and distribute it among the spaces in the line
    const remain = MAX_WIDTH - currentWidth;
    const spaceCount = current.tokens.length - 1;
    const spaceWidth = remain / spaceCount;
    current.spacing = spaceWidth;
}
```

Actually, the `TextMetrics` returned by the `measureText` method contains very many fields, which are mainly used in different scenarios. When drawing rich text layout, you mainly focus on `fontBox` and `width` related fields, and you need to prepare the positions of `LineBox` and `Token` based on this data.

- `width`: The rendered width of the text.
- `actualBoundingBoxLeft`: The distance from the alignment point to the left side of the actual text ink.
- `actualBoundingBoxRight`: The distance from the alignment point to the right side of the actual text ink.
- `actualBoundingBoxAscent`: The distance from the baseline to the top of the actual text ink.
- `actualBoundingBoxDescent`: The distance from the baseline to the bottom of the actual text ink.
- `fontBoundingBoxAscent`: The distance from the baseline to the top of the entire glyph bounding box of the font, the standard size defined by the font `metrics`.
- `fontBoundingBoxDescent`: The distance from the baseline to the bottom of the entire glyph bounding box of the font, the standard size defined by the font `metrics`.
- `emHeightAscent`: The distance from the baseline to the top of the `em` box, approximately `fontBoxAscent`, tied to `font-size`.
- `emHeightDescent`: The distance from the baseline to the bottom of the `em` box, approximately `fontBoxDescent`, tied to `font-size`.
- `hangingBaseline`: The distance from the baseline to the hanging baseline, used by Devanagari/Thai etc., mostly `0`.
- `alphabeticBaseline`: The distance from the baseline to the alphabetic baseline, usually `0`.
- `ideographicBaseline`: The distance from the baseline to the ideographic baseline, used by Chinese/Japanese/Korean text.

## Layout Drawing
Calculating layout and rendering text are handled separately. In fact, because our editor here is relatively lightweight, the structural lines can be computed in advance and then used directly at render time. When truly doing complex rich text structure rendering, it's usually implemented with pagination plus virtual scroll rendering, so that it can calculate and render on demand, and calculation and rendering can also be interleaved on top of the structural lines.

There is also a special case: if you need to jump directly to a certain `hash` position, you still need to compute the structural lines before that `hash` position in advance, and then only render the pages near that position. This differs from the non-paginated case — without pagination you can directly render nearby blocks, and the actual position can be determined by the content's own position, just locking the viewport as the user continues to scroll.

When drawing the layout, you need to align the baseline first. The data prepared earlier is the text's own layout data, not the actual computed baseline position. So when rendering, you need to calculate the baseline position based on `maxMetrics`, that is, the half leading `line-gap` mentioned earlier and the `y` offset of the `fillText` method.

```js
// Calculate the baseline alignment based on line height and the largest text, unified baseline for the whole line
const lineHeight = line.maxFontSize * LINE_HEIGHT;
const ascent = line.maxMetrics?.fontBoundingBoxAscent || DEFAULT_FONT_SIZE;
const descent = line.maxMetrics?.fontBoundingBoxDescent || 0;
const halfLeading = (lineHeight - ascent - descent) / 2;
currentY = currentY + halfLeading + ascent;
```

After that, what needs attention is that when drawing the background color, you need to draw contiguous background colors within the line; otherwise, when drawing italic characters one by one, the background color will cover the upper-right part of the character on the left. Drawing contiguously avoids this problem — draw the background first and then the text, and it will cover correctly. Of course, you can also do layered drawing to avoid this problem.

```js
// Draw contiguous background
if (prev?.attrs?.background !== token.attrs?.background && token.attrs?.background) {
  const normalHalfLeading = Math.max(0, halfLeading);
  ctx.fillStyle = token.attrs?.background;
  const rectHeight = lineHeight - normalHalfLeading * 2;
  let rectWidth = 0;
  for (let k = i; k < len; k++) {
    const tokenK = line.tokens[k];
    const nextTokenK = line.tokens[k + 1];
    rectWidth = rectWidth + tokenK.metrics.width + (line.spacing || 0);
    if (nextTokenK.attrs?.background !== token.attrs?.background) break;
  }
  ctx.fillRect(currentX, y + normalHalfLeading, rectWidth, rectHeight);
}
```

At this point, drawing the text is quite simple — you just need to calculate the text position based on the token's `metrics`. Here you can also draw reference lines based on the `y` position, mainly to draw the line height position and the baseline position. In the example, there are a blue baseline reference line and a red line height reference line respectively.

```js
// Draw text
ctx.font !== token.font && (ctx.font = token.font);
ctx.fillStyle = token.attrs?.color || TEXT_COLOR;
ctx.fillText(token.char, currentX, currentY);
currentX = currentX + token.metrics.width + (line.spacing || 0);
```

## Summary
Here we discussed the structure and style drawing scheme of `Canvas` rich text rendering, compared the baseline correspondence between `vertical-align` and `textBaseline`, and explained the calculation of `ascent/descent`, half leading, and the baseline `y` offset. Based on `TextMetrics`, we designed the `Token` and `LineBox` structures, and implemented unified baseline, gap allocation, contiguous background, and character-by-character drawing. Next, we can talk about the canvas focus implementation, infinite canvas, `Resize` interaction, reference line capabilities, and other related schemes.

## Daily Question

- <https://github.com/WindRunnerMax/EveryDay>

## References

- <https://juejin.cn/post/7245922875181826108>
- <https://wanglin2.github.io/canvas-editor-demo/>
- <https://cloud.tencent.cn/developer/article/2135174>
