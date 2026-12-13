# Canvas编辑器之富文本渲染能力设计
在先前我们基于`Canvas`设计的轻量级`DOM`基础上，实现了选中绘制与拖拽多选交互方案。在这里，我们来聊聊富文本内容渲染在`Canvas`上的方案，在这里主要关注的是富文本渲染的结构与样式绘制方案。

* 在线编辑: <https://windrunnermax.github.io/CanvasEditor>
* 开源地址: <https://github.com/WindRunnerMax/CanvasEditor>

<details>
<summary><strong>Canvas 简历编辑器项目系列文章</strong></summary>

* [掘金老给我推 Canvas, 我也学习 Canvas 做了个简历编辑器](./基于Canvas构建简历编辑器.md)
* [Canvas 简历编辑器#2-数据结构与 History(undo/redo)](./Canvas编辑器之数据结构设计.md)
* [Canvas 简历编辑器#3-我的剪贴板里究竟有什么数据](./Canvas编辑器之剪贴板数据处理.md)
* [Canvas 简历编辑器#4-图形绘制与状态管理(轻量级 DOM)](./Canvas编辑器之图形状态管理.md)
* [Canvas 简历编辑器#5-Monorepo+Rspack 工程实践](./Canvas编辑器之Rspack工程实践.md)
* [Canvas 简历编辑器#6-层级渲染与事件管理能力设计](./Canvas编辑器之层级渲染事件管理.md)
* [Canvas 简历编辑器#7-选中绘制与拖拽多选交互方案](./Canvas编辑器之选中绘制交互方案.md)
* [Canvas 简历编辑器#8-富文本排版结构与样式绘制方案](./Canvas编辑器之富文本渲染能力设计.md)

</details>

## 概览
在`Canvas`上绘制文本是件复杂的事情，因为文本的绘制需要完全自行控制排版，包括字体、字号、颜色、对齐方式等，这其实意味着重写了浏览器的文本绘制引擎。其实从`API`就可以看出来，`measureText`方法的返回值`TextMetrics`对象存在`12`个参数。

实际上，在`AI`的辅助下我们可以非常迅速的完成这件事，然而让其将整件事完整的教给我，却是有些难度，我用了不少时间才理解了字体渲染的相关问题。因此对于这个文本渲染，还是有必要做一些笔记的，当然现在只需要简单做下记录即可。

除了在简历编辑器上实现了富文本渲染之外，这里还有个精简的示例:

- <https://github.com/WindRunnerMax/webpack-env/tree/master/packages/canvas-rich-text>

## 结构计算
基于`DOM`绘制文本，浏览器可以直接根据`DOM`结构计算出文本的排版信息，包括字体、字号、颜色、对齐方式等。而在`Canvas`上绘制文本时，需要自行计算`Canvas`上绘制的文本的排版信息，这也就是实现文本渲染引擎的核心。

`Canvas`实际上是浏览器对外暴露的比较底层的接口，其`API`都非常简单，因此需要自行组合`API`，才能实现复杂的文本渲染效果，封装度低意味着自由度高。`Chrome`使用的`Canvas 2D`绘制引擎是`Skia`，这个也可以简单了解下。

浏览器的`DOM`实现的文字排版模式还是被广泛接受的，因此实现的编辑器中绘制类似`DOM`的内容是比较合理的。在浏览器中有个`vertical-align`属性，用于控制行内盒的垂直对齐方式，其表现会类似于`Canvas`上的`CanvasTextBaseline`属性，近似的对应关系如下:

| `CSS vertical-align` | `Canvas textBaseline` | 说明 |
|---|---|---|
| `baseline` 默认 | `alphabetic` 默认 | 都锚定字母基线，最接近 |
| `middle` | `middle` | 语义一致，实现有差异 |
| `top` | `top` | 近似，但`CSS`的`top`是行盒顶部，`Canvas`是`em`方框顶部 |
| `bottom` | `bottom` | 同上，`CSS`是行盒底部，`Canvas`是`em`方框底部 |
| `text-top` | `top` | 近似，字体升部顶端 |
| `text-bottom` | `bottom` | 近似，字体降部底端 |
| `sub` / `super` | 无 | 无对应，需手动 `fillText` 加偏移 |
| `length` / `%` | 无直接对应 | 用 `y` 坐标手动控制 |

需要注意的是，因为`CSS`是盒模型，且`vertical`仅作用于行内模型，本质上是将文本放在行盒内，然后将这个盒对齐到行基线上。而行本身会存在一个零宽度的`strut`，也就是该行的公共基线，其他文本的基线位置都是相对行基线计算，行基线在大多数情况下都是`baseline`值。

```
行盒顶 ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄
        │   ┌────────┐   ┌────────┐
        │   │        │   │        │
        │   │        │   │        │
  [strut]   │  base  │   │  mid - │ ── 该位置会实际对齐基线(往下移动)
        │   │        │   │        │
------------------------------------------  基线
        │   └────────┘   └────────┘
行盒底 ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄
```

默认浏览器中`DOM`排版的`vertical-align`属性为`baseline`，对应`Canvas`实现的`TextBaseline`属性为`alphabetic`。`alphabetic`是默认基线，锚在字母底部的基线上，是拉丁文字排版的标准参照。

关于这个基线，是需要理解一下的，理论上来说单行内容需要统一行基线。主要是文字不仅是一个矩形，字母会有高低错落，`b`上探、`g`下沉、`x`只占中段，只有一条所有字母共用的基线才能让一行字整齐排成一条线，所以排版用基线而非矩形定位。

```
---------------------  ← em 方框顶 / ascender 附近
#   #
#   #  #####
#####  #   #
#   #  #   #
#   #  #####
           # --------  ← alphabetic 基线
       #####
---------------------  ← em 方框底 / descender
```

基线是视觉上的对齐线，像是`g`字符会延伸到基线下方，对齐的位置应该是`g`字符小尾巴的上方。所以测量文本是需要`ascent`以及`descent`来计算渲染`y`位置的，也就是需要计算行高的两端的半行距`line-gap`以及`fillText`方法的`y`偏移量。

- `halfLeading = (lineHeight - ascent - descent) / 2`
- `y = yTop + halfLeading + ascent`

因此，在这里需要根据`TextMetrics`来计算需要准备的数据，包括每个文本节点本身的位置作为`Token`，以及结构行作为`LineBox`的内容。注意这里不是以`\n`划分的段落行，而是实际能够渲染出来的结构行。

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

在计算文本位置时，`Token`的度量通常是根据文本的`font-style`、`font-weight`、`font-size`、`font-family`属性来计算，在计算之前首先需要将这部分设置好。由于测量会有一定消耗，因此缓存字形读两是有必要的，此外直接缓存字的缓存命中率会更高一些。

```js
// 测量文本矩阵并缓存
const font = getFontKey(text.attrs);
font !== ctx.font && (ctx.font = font);
const fontKey = `${font}-${text.char}`;
const metric = CACHE[fontKey] || ctx.measureText(text.char);
CACHE[fontKey] = metric;
```

需要关注的是，结构行的行高是预设好的，根据行内最大的字体大小以及行高倍率来计算。实际对齐位置并不是`middle`的形式，也就是多种字体混排的时候并不是要将所有内容都居中对齐，因此行的基线位置是要由最大的字体位置来确定的，所以需要留存`maxMetrics`。

```js
// 记录最大的字号和文本矩阵
const fontSize = getFontSize(text.attrs);
if (current.maxFontSize < fontSize) {
  current.maxFontSize = fontSize;
  current.maxMetrics = metric;
}
```

此外，还需要注意的是，由于文本之间是有空隙的，整行内容可能不会恰好填充到行高，所以需要根据`width`来计算可以分配给每个`Token`之间的间隙位置。不过这个情况需要判断一下，如果改行内容不是折行而是实际`\n`的话，就不能增加空隙。

```js
if (!eol) {
    // 计算剩余宽度, 分配到行内的 space 之间
    const remain = MAX_WIDTH - currentWidth;
    const spaceCount = current.tokens.length - 1;
    const spaceWidth = remain / spaceCount;
    current.spacing = spaceWidth;
}
```

实际上`measureText`方法返回的`TextMetrics`中，包含字段非常多，这些字段主要是用于不同的场景。那么在绘制富文本排版时，则主要关注`fontBox`以及`width`相关字段，需要基于这些数据准备好`LineBox`和`Token`的位置。

- `width`: 文字渲染宽度。
- `actualBoundingBoxLeft`: 对齐点到实际文字墨迹左边的距离。
- `actualBoundingBoxRight`: 对齐点到实际文字墨迹右边的距离。
- `actualBoundingBoxAscent`: 基线到实际文字墨迹顶部的距离。
- `actualBoundingBoxDescent`: 基线到实际文字墨迹底部的距离。
- `fontBoundingBoxAscent`: 基线到字体整个字形包围盒的顶部距离，字体定义`metrics`标准尺寸。
- `fontBoundingBoxDescent`: 基线到字体整个字形包围盒的底部距离，字体定义`metrics`标准尺寸。
- `emHeightAscent`: 基线到`em`方框顶部的距离，约为`fontBoxAscent`，与`font-size`挂钩。
- `emHeightDescent`: 基线到`em`方框底部的距离，约为`fontBoxDescent`，与`font-size`挂钩。
- `hangingBaseline`: 基线到悬挂`hanging`基线的距离，天城文/泰文等用，多数为`0`。
- `alphabeticBaseline`: 基线到字母`alphabetic`基线的距离，通常为`0`。
- `ideographicBaseline`: 基线到表意`ideographic`基线的距离，中日韩文字用。

## 排版绘制
计算排版和渲染文本是分开处理的，实际上由于我们这里编辑器比较轻量，是可以将结构行提前算出来，然后在渲染时直接使用。而真正做复杂的富文本结构渲染时，通常是实现分页加虚拟滚动渲染，这样是可以按需计算并渲染的，也可以在结构行的基础上穿插计算与渲染。

还有个特殊的例子，如果需要直接跳转到某个`hash`位置，那么还是需要将该`hash`位置前的结构行提前算出来，然后只渲染该位置附近的页。这个跟不分页的情况下不太一样，不分页可以直接渲染附近的块，实际位置可以由内容本身的位置决定，用户继续滚动时锁定视口即可。

绘制排版时，需要先对齐基线，先前准备的数据是文字本身的排版数据，并不是实际计算的基线位置。因此在渲染的时候，需要根据`maxMetrics`来计算基线位置，也就是先前提到的半行距`line-gap`以及`fillText`方法的`y`偏移量。

```js
// 基于行高与最大的文字计算基线对齐, 全行统一基线
const lineHeight = line.maxFontSize * LINE_HEIGHT;
const ascent = line.maxMetrics?.fontBoundingBoxAscent || DEFAULT_FONT_SIZE;
const descent = line.maxMetrics?.fontBoundingBoxDescent || 0;
const halfLeading = (lineHeight - ascent - descent) / 2;
currentY = currentY + halfLeading + ascent;
```

之后需要关注的是，绘制背景色时，需要将行内连续的背景颜色绘制出来，否则在逐个绘制斜体字的情况下，背景颜色会覆盖左侧字符的右上角部分区域。连续绘制则可以避免这个问题，先绘制背景再绘制文字就可以正常覆盖，当然也可以做分层绘制避免这个问题。

```js
// 绘制连续背景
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

至此绘制文本则比较简单了，这里只需要根据`token`的`metrics`来计算文字的位置即可。在这里还可以根据`y`的位置绘制参考线，主要是将行高的位置以及基线位置绘制出来，在示例中分别有蓝色基线参考线和红色行高参考线。

```js
// 绘制文字
ctx.font !== token.font && (ctx.font = token.font);
ctx.fillStyle = token.attrs?.color || TEXT_COLOR;
ctx.fillText(token.char, currentX, currentY);
currentX = currentX + token.metrics.width + (line.spacing || 0);
```

## 总结
在这里我们聊了`Canvas`富文本渲染的结构与样式绘制方案，对比了`vertical-align`与`textBaseline`的基线对应关系，说明了`ascent/descent`、半行距与基线`y`偏移的计算方式。基于`TextMetrics`设计了`Token`与`LineBox`结构，并实现了统一基线、间隙分配、连续背景和逐字绘制。那么再往后，我们就可以聊一聊画布的焦点实现、无限画布、`Resize`交互、参考线能力等相关方案。

## 每日一题

- <https://github.com/WindRunnerMax/EveryDay>


## 参考

- <https://juejin.cn/post/7245922875181826108>
- <https://wanglin2.github.io/canvas-editor-demo/>
- <https://cloud.tencent.cn/developer/article/2135174>
