## 实现三栏布局的方法
## flex
## css中position有哪些属性？
position有五个属性：
* static 静态的，默认属性
* absolute 绝对定位，相对于第一个非static的父级框，脱离文档流
* relative 相对定位，相对于根元素或最近父级框，不脱离文档流
* fixed 绝对定位，相对于浏览器窗口进行定位，脱离文档流
* inherit 继承父元素属性
## css实现三角形
```css
<div class='triangle'></div>
.triangle {
  border: 100px solid transparent;
  border-bottom: 100px solid red;
}
