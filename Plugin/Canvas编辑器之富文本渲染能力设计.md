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

`Canvas`实际上是浏览器对外暴露的比较底层的接口，其`API`都非常简单，因此需要自行组合`API`，才能实现复杂的文本渲染效果。`Chrome`使用的`Canvas 2D`绘制引擎是`Skia`，这个也可以稍微了解下。

浏览器的`DOM`形式的排版引擎还是被广泛接受的，因此在这里实现的编辑器中绘制类似`DOM`的内容是比较合理的，那么在这里实现的就是浏览器中`DOM`排版的`vertical-align`属性为`baseline`时的效果。



## 排版绘制


## 每日一题

- <https://github.com/WindRunnerMax/EveryDay>


## 参考

- <https://juejin.cn/post/7245922875181826108>
- <https://github.com/WindRunnerMax/CanvasEditor>
- <https://wanglin2.github.io/canvas-editor-demo/>
