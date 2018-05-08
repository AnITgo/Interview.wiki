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
