## node模块原理
```var module = {`
  `id:'hello',`
  `exports:{}`
`}`
`var load = function(module){`
  `//导入hello.js代码`
  `function greet(name){`
    `console.log('hello'+name!);`
  `}`
  `module.exports = greet;`
  `//hello.js代码结束`
  `return module.exports;`
`}`
`var exported = load(module);`
`save(module, exported);```
