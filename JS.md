## 手写Ajax
## window.name跨域
## Js页面优化有哪些方法
## HTML+CSS+Js 实现监听所有的标签<a>，实现用户点击<a>时，若网址中含有数字，则弹出确认框，点击确认后进行跳转。
```html
<div id="links">
  <a href="https://www.baidu.com"></a>
  <a href="https://www.google.com"></a>
  <a href="https://www.12306.com"></a>
</div>
```

```js
var links = document.querySelector('#links');
links.addEventListener('click', function(e){
  var a = e.target;
  if(a.tagName == 'A'){
    if(a.href.search(/\d/)>0){
      if(confirm('链接中有数字') == false){
        e.preventDefault();
      }
    }
  }
})
```

ps: 弹出提示框的其他方法：
```html
<a href="https://www.baidu.com" onclick="if(confirm('确认吗？')==false)return false;">
```
必须onclick中return false

## promise
promise对象只有三种状态：pending未完成、fulfilled已完成、rejected已失败。并且promise对象只能从pending到fulfilled或者从pending到rejected。promise的返回值也需要是promise对象。


promise的缺点：
1. 无法取消，一旦创建就会立即执行，无法中途取消
2. 如果不设置回调函数，无法获得promise内部抛出的错误
3. 在pending状态时，无法得知目前进展到哪一步
## 实现继承的几种方法
```js
  
```
## new操作符
```js
function anotherNew(){
  var obj = new Object(); //从Object.prototype上克隆一个对象
  var constructor = [].shift.call(arguments); // 取得外部传入的构造器
  obj.__proto__ = constructor.prototype;   // 指向正确的原型
  var ret = constructor.apply(obj,arguments); //借用外部传入的构造器给obj设置属性
  return typeof obj === 'object' ? ret : obj; //确保构造器总是返回一个对象
}
```
## 理解代码
```js
var bind = Function.prototype.call.bind(Function.prototype.bind)
```
## ES6有哪些新特性
## 长连接
## 跨域请求
## 给一个无序列表绑定事件响应
```js
<ul id='list'>
  <li>1</li>
  <li>2</li>
  <li>3</li>
  <li>4</li>
</ul>
var ul = document.querySelector('#list');
ul.addEventLister('click',function(e){
  var l = e.target;
//若点击的标签中有子标签，需要冒泡事件传播机制解决
  while(l.tagName !== 'LI'){
     if(l === ul){
       l=null;
       break;
    }
    l = l.parentNode;
  }
  if(l){
    console.log('点击事件内容');
  }
})；
```
## 事件机制
## 事件的执行顺序
绑定事件的三种方法：
1. onclick (包含两种方法，一种在标签中声明onclick，一种在js代码中添加onclick事件)
2. addEventListener()
3. href='javescript:fun()'


三者的执行顺序如下：


1. 若标签中存在onclick，且js代码中没有添加onclick事件，则首先执行标签中onclick
2. 若标签中存在onclick，且js代码中有添加onclick事件，则覆盖掉标签中的onclick事件
3. js代码中的事件按代码顺序执行
4. href中的事件总是最后执行
