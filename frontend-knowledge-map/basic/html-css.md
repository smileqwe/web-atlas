# HTML和CSS基础知识

## HTML部分

### 核心知识点
1. **语义化标签**：
   - `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`
   - 提高代码可读性、SEO友好、无障碍访问

2. **HTML5新特性**：
   - 语义化标签
   - Canvas绘图
   - 本地存储(localStorage/sessionStorage)
   - Web Workers
   - Web Socket
   - 地理位置API
   - 拖放API

3. **SEO优化**：
   - 合理使用title、meta标签
   - 语义化HTML结构
   - 内部链接和外部链接
   - 图片alt属性
   - 合理的URL结构

4. **无障碍设计**：
   - 图片alt属性
   - 表单label关联
   - ARIA属性
   - 键盘可访问性

### 常见面试题

#### 1. 什么是HTML语义化？为什么要使用语义化标签？
**答案**：
HTML语义化是指使用恰当的HTML标签来表示内容的结构和含义，而不是仅仅为了样式或布局。

使用语义化标签的好处：
- 提高代码可读性和可维护性
- 有利于SEO，搜索引擎能更好地理解页面内容
- 提高无障碍访问性，屏幕阅读器能更好地解析页面结构
- 减少CSS依赖，有些语义化标签本身就带有默认样式

#### 2. HTML5有哪些新特性？
**答案**：
- 语义化标签：`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`
- Canvas绘图：用于绘制图形、动画等
- 本地存储：localStorage和sessionStorage，提供更大的存储容量
- Web Workers：在后台运行JavaScript，避免阻塞主线程
- Web Socket：提供全双工通信，实现实时数据传输
- 地理位置API：获取用户地理位置信息
- 拖放API：实现元素的拖放功能
- 表单新特性：新的输入类型、表单验证等

#### 3. 请描述HTML文档的渲染过程
**答案**：
1. 解析HTML，构建DOM树
2. 解析CSS，构建CSSOM树
3. 将DOM树和CSSOM树合并，生成渲染树
4. 进行布局(Layout)，计算元素的位置和大小
5. 进行绘制(Painting)，将元素绘制到屏幕上
6. 进行合成(Compositing)，将绘制的图层合并并显示

## CSS部分

### 核心知识点
1. **盒模型**：
   - 标准盒模型：width/height = 内容区宽度/高度
   - IE盒模型：width/height = 内容区宽度/高度 + padding + border
   - CSS3 `box-sizing` 属性：`content-box`(标准盒模型)、`border-box`(IE盒模型)

2. **Flexbox布局**：
   - 一维布局模型
   - 容器属性：`flex-direction`, `flex-wrap`, `justify-content`, `align-items`, `align-content`
   - 项目属性：`order`, `flex-grow`, `flex-shrink`, `flex-basis`, `align-self`

3. **Grid布局**：
   - 二维布局模型
   - 容器属性：`grid-template-columns`, `grid-template-rows`, `grid-gap`, `justify-items`, `align-items`
   - 项目属性：`grid-column`, `grid-row`, `justify-self`, `align-self`

4. **响应式设计**：
   - 媒体查询(`@media`)
   - 弹性布局(Flexbox)
   - 网格布局(Grid)
   - 相对单位(rem, em, vw, vh)

5. **CSS预处理器**：
   - Sass/Less/Stylus
   - 变量、嵌套、混合宏、继承等特性
   - 提高CSS代码的可维护性和复用性

6. **CSS模块化**：
   - CSS Modules
   - CSS-in-JS(如styled-components, emotion)
   - 避免样式冲突，提高样式的可维护性

### 常见面试题

#### 1. 请解释CSS盒模型
**答案**：
CSS盒模型是CSS布局的基础，它描述了元素在页面中所占空间的大小。

盒模型由四个部分组成：
- 内容区(content)：元素的实际内容
- 内边距(padding)：内容区与边框之间的空间
- 边框(border)：围绕内容区和内边距的边框
- 外边距(margin)：元素与其他元素之间的空间

CSS盒模型有两种：
- 标准盒模型(`content-box`)：width/height = 内容区宽度/高度
- IE盒模型(`border-box`)：width/height = 内容区宽度/高度 + padding + border

可以通过`box-sizing`属性切换盒模型类型。

#### 2. Flexbox和Grid布局有什么区别？
**答案**：
- Flexbox是一维布局模型，适合处理单行或单列的布局
- Grid是二维布局模型，适合处理同时涉及行和列的复杂布局
- Flexbox主要用于组件内部的布局，Grid主要用于页面级别的布局
- Flexbox的容器属性和项目属性更多，Grid的网格线和网格区域概念更强大

#### 3. 什么是BFC？如何创建BFC？
**答案**：
BFC(Block Formatting Context)是块级格式化上下文，是一个独立的渲染区域，规定了内部块级元素的布局方式，与外部元素无关。

创建BFC的方式：
- 根元素(html)
- 浮动元素(float不为none)
- 绝对定位元素(position为absolute或fixed)
- 行内块元素(display为inline-block)
- 表格单元格(display为table-cell)
- 表格标题(display为table-caption)
- overflow不为visible的块元素
- display为flow-root的元素

BFC的特性：
- 内部元素垂直排列
- 内部元素的margin不会与外部元素的margin重叠
- BFC区域不会与浮动元素重叠
- BFC可以包含浮动元素，清除内部浮动

#### 4. 如何实现响应式设计？
**答案**：
响应式设计是指网页能够根据不同设备的屏幕尺寸和分辨率自动调整布局和样式。

实现响应式设计的方法：
- 使用媒体查询(`@media`)根据不同屏幕尺寸应用不同的CSS样式
- 使用弹性布局(Flexbox)和网格布局(Grid)实现灵活的布局
- 使用相对单位(rem, em, vw, vh)而不是固定单位(px)
- 图片使用max-width: 100%确保自适应
- 设计移动优先的布局，然后逐步扩展到更大屏幕

#### 5. CSS优先级是如何计算的？
**答案**：
CSS优先级决定了哪个CSS规则会被应用到元素上，优先级从高到低依次为：

1. !important声明
2. 行内样式(style属性)
3. ID选择器(#id)
4. 类选择器(.class)、伪类选择器(:hover)、属性选择器([type="text"])
5. 标签选择器(div)、伪元素选择器(::before)
6. 通配符选择器(*)、子选择器(>)、相邻兄弟选择器(+)

优先级计算规则：
- 每个ID选择器记为100分
- 每个类选择器、伪类选择器、属性选择器记为10分
- 每个标签选择器、伪元素选择器记为1分
- 通配符选择器、子选择器、相邻兄弟选择器记为0分
- 比较优先级时，将所有选择器的分数相加，分数越高优先级越高
- 如果分数相同，则后面定义的规则优先级更高

#### 6. 什么是CSS预处理器？有哪些常见的CSS预处理器？
**答案**：
CSS预处理器是一种扩展CSS的工具，它引入了变量、嵌套、混合宏、继承等特性，使CSS代码更加模块化、可维护和可复用。

常见的CSS预处理器：
- Sass/SCSS：使用Ruby编写，语法类似CSS，支持嵌套、变量、混合宏、继承等
- Less：使用JavaScript编写，语法类似CSS，支持嵌套、变量、混合宏、继承等
- Stylus：使用Node.js编写，语法更简洁，支持省略括号和分号

CSS预处理器需要通过编译工具转换为普通CSS才能在浏览器中使用。

#### 7. 请解释CSS Modules
**答案**：
CSS Modules是一种CSS模块化方案，它允许将CSS样式局部化，避免样式冲突。

CSS Modules的特点：
- 局部作用域：默认情况下，CSS Modules生成的类名是唯一的，避免了全局样式冲突
- 模块依赖：可以在JavaScript中导入CSS模块，实现组件级别的样式管理
- 命名约定：使用驼峰命名或短横线命名，支持嵌套选择器
- 支持CSS预处理器：可以与Sass/Less等预处理器一起使用

CSS Modules的使用方法：
```css
/* styles.module.css */
.container {
  width: 100%;
  padding: 20px;
}

.title {
  font-size: 24px;
  color: #333;
}
```

```js
// component.js
import styles from './styles.module.css';

function Component() {
  return (
    <div className={styles.container}>
      <h1 className={styles.title}>Hello World</h1>
    </div>
  );
}
```

## 总结
HTML和CSS是前端开发的基础，掌握好HTML语义化、CSS布局模型、响应式设计等核心知识点对于面试和实际开发都非常重要。同时，了解SEO优化和无障碍设计也是现代前端开发的必备技能。