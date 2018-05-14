## div水平垂直居中的方法
## 如何自适应移动端和pc端
## 实现三栏布局的方法

圣杯布局

```css
<div class='container'>
  <div class='main'><div>
  <div class='left'><div>
  <div class='right'></div>
<div>
.container{
  margin-left:100px;
  margin-right:300px;
}
.main{
  width:100%;
  height:200px;
  float:left;
}
.left{
  width:100px;
  height:200px;
  float:left;
  margin-left:-100%;
  position:relative;
  left:-100px;
}
.right{
  width:300px;
  height:200px;
  float:left;
  margin-left:-300px;
  position:relative;
  left:300px;
}
```
双飞翼布局

```css

```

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
