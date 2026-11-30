# JavaScript 学习笔记
## 一、JavaScript 是什么
JavaScript（简称 JS）是跑在**浏览器里**的编程语言，负责网页的**交互和动态效果**：
点按钮弹出提示、切换图片、倒计时、表单校验、数字变化等。
- HTML 搭骨架，CSS 做装修，JS 让房子"动起来"。
- JS 和 Java 名字像，但不是一回事；语法思路有相通之处（变量、条件、循环、函数），可以对照着学。
---
## 二、JS 写在哪里
### 1. 外部文件（推荐）
单独建一个 `.js` 文件，在 HTML 底部用 `<script>` 引入。
```html
<script src="main.js"></script>
```
### 2. 直接写在页面里
```html
<script>
  alert("Hello");
</script>
```
> 一般把 `<script>` 放在 `</body>` 前面，保证页面元素先加载出来，JS 才能找到它们。
---
## 三、变量
用 `let` 声明会变化的量，用 `const` 声明固定不变的值。
```js
let age = 18;        // 可以改
const name = "刘洪志"; // 不能改
```
和 Java 对照：
| JS | 含义 | 类似 Java |
|---|---|---|
| `let x = 1;` | 可变变量 | `int x = 1;` |
| `const x = 1;` | 常量 | `final int x = 1;` |
> JS 不用提前写死类型，数字、字符串都直接赋值。
---
## 四、常见数据类型
```js
let num = 10;          // 数字 Number
let str = "你好";       // 字符串 String
let flag = true;       // 布尔 Boolean
let arr = [1, 2, 3];  // 数组 Array
let obj = { name: "洪志", age: 18 }; // 对象 Object
```
- 字符串可以用单引号或双引号。
- 数组下标从 0 开始，和 Java 一样。
```js
let arr = ["篮球", "编程", "健身"];
console.log(arr[0]); // 输出：篮球
```
---
## 五、运算符、条件、循环
### 1. 常用运算符
```js
+   // 加、拼接字符串
-   // 减
*   // 乘
/   // 除
=== // 判断相等（JS 推荐用 ===，比较值和类型）
!== // 判断不等
>   // 大于
<   // 小于
&&  // 并且
||  // 或者
```
### 2. 条件判断

```js
if (score >= 60) {
  console.log("及格");
} else {
  console.log("没及格");
}
```
### 3. 循环
```js
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```
语法和 Java 的 `for` 基本一致。
---
## 六、函数
一段可以重复调用的代码，用 `function` 声明。
```js
function greet(name) {
  return "你好，" + name;
}
let msg = greet("洪志");
console.log(msg); // 你好，洪志
```
- 括号里是参数。
- `return` 返回结果；不写 `return` 就返回空。
---
## 七、DOM：让 JS 操作网页（重点）
DOM 就是把页面上的每个标签看成一个对象，JS 可以找到它、改它、给它绑事件。
### 1. 找到元素
```js
// 通过 class 找
let card = document.querySelector(".card");
// 通过 id 找
let title = document.querySelector("#title");
```
### 2. 改文字
```js
title.textContent = "新的标题";
```
### 3. 改样式
```js
card.style.color = "red";
card.style.backgroundColor = "#eee";
```
### 4. 绑定点击事件（最常用）
```js
let btn = document.querySelector("button");
btn.onclick = function () {
  alert("按钮被点了！");
};
```
意思：找到按钮，给它挂上"被点击时执行"的函数。
---
## 八、两个常用输出方式
```js
console.log(变量);  // 打印到浏览器控制台（F12 可看）
alert("提示文字");  // 弹出一个提示框
```
调试时优先用 `console.log`，看变量到底是什么值。
---
## 九、最小完整示例
`index.html`：
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>交互练习</title>
</head>
<body>
  <h1 id="title">原标题</h1>
  <button id="btn">点我换标题</button>
  <script src="main.js"></script>
</body>
</html>
```
`main.js`：
```js
let title = document.querySelector("#title");
let btn = document.querySelector("#btn");
btn.onclick = function () {
  title.textContent = "标题被我改啦！";
  title.style.color = "blue";
};
```
效果：打开页面，点一下按钮，标题文字变成新内容并变成蓝色。
---
## 十、学习要点小结
1. JS 负责交互，核心是"找到元素 → 改变它 → 响应事件"。
2. 变量用 `let` / `const`；条件、循环、函数和 Java 思路相通。
3. `querySelector` 找元素，`textContent` 改文字，`style` 改样式，`onclick` 绑点击。
4. `console.log` 是最常用的调试手段，F12 打开控制台查看。
5. 先把"按钮点击改文字/样式"这个例子练熟，大部分入门交互都基于这个套路。
