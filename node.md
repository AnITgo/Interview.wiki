## nextTick()
## node模块原理
利用闭包，先声明一个module对象，然后将module作为参数传入load函数，使module始终存在内存中，将hello.js代码导入load函数中，将输出结果赋值到到module.exports并返回。这样就可以加载模块后调用。
```js
var module = {
  id:'hello',
  exports:{}
}
var load = function(module){
  //导入hello.js代码
  function greet(name){
    console.log('hello'+name!);
  }
  module.exports = greet;
  //hello.js代码结束
  return module.exports;
}
var exported = load(module);
save(module, exported);
```
## exports/module.exports
node会自动创建一个module对象，module对象中，属性exports默认为{}一个空对象，当引入的是一个变量的时候，exports.abc = function(){} 与 module.exports.abc = function(){}没有区别；当引入的变量是一个函数或者数组时，则只能使用module.exports = function(){}。因为给exports赋值无效，仍为空对象。
## es6 import 与 require的区别
import是一个解构过程，require是一个赋值过程；import是编译时的，require则是运行时的，import需要放在文件的头部，require则不需要。
## es6模块与commonjs模块的差异
