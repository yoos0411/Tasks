# CSS 学习笔记

## 一、CSS 是什么

CSS（Cascading Style Sheets，层叠样式表）负责网页的**外观和排版**：
颜色、字号、大小、位置、间距、背景、圆角、居中等等。

- 不改内容，只改"长什么样"。
- 一句话：HTML 搭骨架，CSS 做装修。

> 类比：毛坯房刷什么颜色的墙、家具摆在哪、窗帘什么款式，都是 CSS 管的事。

---

## 二、CSS 的三种引入方式

### 1. 外部样式表（推荐，正式项目用这个）
单独建一个 `.css` 文件，在 HTML 的 `head` 里用 `<link>` 引入。

```html
<head>
  <link rel="stylesheet" href="style.css">
</head>
```

```css
/* style.css */
h1 {
  color: blue;
}
```

### 2. 内部样式表
写在 HTML 的 `<head>` 里的 `<style>` 标签中，适合单页面临时使用。

```html
<head>
  <style>
    p {
      font-size: 16px;
    }
  </style>
</head>
```

### 3. 行内样式（不推荐，只在临时改一个元素时用）
直接写在标签的 `style` 属性里。

```html
<p style="color: red;">这行字是红色的</p>
```

---

## 三、基本写法

一条样式由**选择器** + **声明块**组成：

```css
选择器 {
  属性名: 属性值;
  属性名: 属性值;
}
```

例子：

```css
h1 {
  color: blue;       /* 文字颜色 */
  font-size: 28px;   /* 字号 */
}
```

---

## 四、常用选择器

### 1. 标签选择器
直接写标签名，选中页面上所有该标签。

```css
p {
  color: gray;
}
```

### 2. 类选择器（最常用）
HTML 里写 `class="名字"`，CSS 里用 `.名字` 选中。一个 class 可以给多个元素用。

```html
<div class="card">内容</div>
```

```css
.card {
  background: #f5f5f5;
}
```

### 3. id 选择器
HTML 里写 `id="名字"`，CSS 里用 `#名字` 选中。id 全页面唯一。

```html
<div id="header">顶部</div>
```

```css
#header {
  height: 60px;
}
```

| 选择器 | 写法 | 适用场景 |
|---|---|---|
| 标签选择器 | `p {}` | 统一改某一类标签 |
| 类选择器 | `.card {}` | 最常用，可复用 |
| id 选择器 | `#header {}` | 页面上唯一的元素 |

---

## 五、常用样式属性

### 1. 文字相关

```css
h1 {
  color: #333;          /* 文字颜色 */
  font-size: 20px;      /* 字号 */
  font-weight: bold;    /* 加粗 */
  text-align: center;    /* 文字居中：left / center / right */
}
```

### 2. 背景相关

```css
.box {
  background-color: #eee;            /* 背景色 */
  background-image: url("bg.jpg");   /* 背景图（了解即可） */
}
```

### 3. 盒子尺寸

```css
.card {
  width: 300px;    /* 宽度 */
  height: 150px;   /* 高度 */
}
```

### 4. 边框与圆角

```css
.card {
  border: 1px solid #ccc;        /* 边框：粗细 样式 颜色 */
  border-radius: 10px;           /* 圆角 */
}
```

### 5. 内边距与外边距（重点）

```css
.card {
  padding: 20px;    /* 内容到盒子边缘的距离（内部留白） */
  margin: 10px;     /* 盒子和外面其他元素的距离（外部间距） */
}
```

- `padding`：盒子**里面**的留白。
- `margin`：盒子**外面**和别人拉开的距离。

### 6. 颜色写法

```css
.red  { color: red; }              /* 颜色名 */
.hex  { color: #ff0000; }          /* 十六进制，最常用 */
.rgba { color: rgba(0, 0, 0, 0.5); } /* 红绿蓝 + 透明度（了解） */
```

---

## 六、盒模型（简单理解）

一个 HTML 元素可以想象成一个盒子，从内到外：

```
┌────────────────── margin（外边距，盒子和别人的距离）
│  ┌────────────── border（边框）
│  │  ┌────────── padding（内边距，内容和边框之间）
│  │  │  内容 width / height
│  │  └──────────
│  └──────────────
└──────────────────
```

- `width/height` 管内容大小。
- `padding` 撑开内部留白。
- `border` 是边框。
- `margin` 把盒子推离其他元素。

---

## 七、几个常用小效果

### 元素水平居中

```css
.box {
  width: 300px;
  margin: 0 auto;   /* 左右外边距自动均分，实现水平居中 */
}
```

### 图片圆角

```css
img {
  border-radius: 50%;   /* 圆形头像 */
}
```

### 鼠标悬停变色

```css
button {
  background: #333;
  color: #fff;
}
button:hover {
  background: #555;   /* 鼠标放上去时变色 */
}
```

---

## 八、最小完整示例

`index.html`：

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>样式练习</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>我的主页</h1>
  <div class="card">
    <p>这是一张卡片。</p>
  </div>
</body>
</html>
```

`style.css`：

```css
body {
  background-color: #f5f5f5;
}

h1 {
  text-align: center;
  color: #222;
}

.card {
  width: 300px;
  margin: 20px auto;
  padding: 20px;
  background: #fff;
  border: 1px solid #ddd;
  border-radius: 10px;
}
```

---

## 九、学习要点小结

1. CSS 只管外观，不改动 HTML 内容。
2. 优先用外部样式表，`class` 选择器最常用。
3. 先记牢：文字颜色、字号、对齐、背景、宽高、边框、圆角、`padding`、`margin`。
4. 理解盒模型：内容 → 内边距 → 边框 → 外边距。
5. `margin: 0 auto` 是常用的水平居中写法。
