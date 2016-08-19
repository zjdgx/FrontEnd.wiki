# (2016/08/05)[javascript模块化开发](https://segmentfault.com/a/1190000000733959)

根据AMD规范，我们可以使用define定义模块，使用require调用模块。

目前，通行的js模块规范主要有两种：CommonJS和AMD。

## AMD规范

AMD 即Asynchronous Module Definition，中文名是“异步模块定义”的意思。它是一个在浏览器端模块化开发的规范，服务器端的规范是CommonJS

模块将被异步加载，模块加载*不影响*后面语句的运行。所有依赖某些模块的语句均放置在回调函数中。

AMD 是 RequireJS 在推广过程中对模块定义的规范化的产出。

### define() 函数

AMD规范只定义了一个函数 define，它是全局变量。函数的描述为：`define(id?, dependencies?, factory);`

### 参数说明：

id：指定义中模块的名字，可选；如果没有提供该参数，模块的名字应该默认为模块加载器请求的指定脚本的名字。如果提供了该参数，模块名必须是“顶级”的和绝对的（不允许相对名字）。

依赖dependencies：是一个当前模块依赖的，已被模块定义的模块标识的数组字面量。依赖参数是可选的，如果忽略此参数，它应该默认为["require", "exports", "module"]。然而，如果工厂方法的长度属性小于3，加载器会选择以函数的长度属性指定的参数个数调用工厂方法。

工厂方法factory，模块初始化要执行的函数或对象。如果为函数，它应该只被执行一次。如果是对象，此对象应该为模块的输出值。

### 模块名的格式

模块名用来唯一标识定义中模块，它们同样在依赖性数组中使用：

```
模块名是用正斜杠分割的有意义单词的字符串
单词须为驼峰形式，或者"."，".."
模块名不允许文件扩展名的形式，如“.js”
模块名可以为 "相对的" 或 "顶级的"。如果首字符为“.”或“..”则为相对的模块名
顶级的模块名从根命名空间的概念模块解析
相对的模块名从 "require" 书写和调用的模块解析
```

### 使用 require 和 exports

创建一个名为`"alpha"`的模块，使用了`require`，`exports`，和名为`"beta"`的模块:

```
define("alpha", ["require", "exports", "beta"], function (require, exports, beta) {
   exports.verb = function() {
	   return beta.verb();
	   //Or:
	   return require("beta").verb();
   }
});
```

require API 介绍： https://github.com/amdjs/amdjs-api/wiki/require

AMD规范中文版：https://github.com/amdjs/amdjs-api/wiki/AMD-(%E4%B8%AD%E6%96%87%E7%89%88)

目前，实现AMD的库有`RequireJS` 、`curl` 、`Dojo` 、`Nodules` 等。

## CommonJS规范

`CommonJS`是服务器端模块的规范，`Node.js`采用了这个规范。Node.JS首先采用了js模块化的概念。

根据CommonJS规范，一个单独的文件就是一个模块。*每一个模块都是一个单独的作用域*，也就是说，在该模块内部定义的变量，无法被其他模块读取，除非定义为global对象的属性。

输出模块变量的最好方法是使用`module.exports`对象。

```
var i = 1;
var max = 30;

module.exports = function () {
  for (i -= 1; i++ < max; ) {
    console.log(i);
  }
  max *= 1.1;
};
```

上面代码通过`module.exports`对象，定义了一个函数，该函数就是模块外部与内部通信的桥梁。

加载模块使用`require`方法，该方法读取一个文件并执行，最后返回文件内部的`module.exports`对象。

CommonJS 规范：[http://javascript.ruanyifeng.com/nodejs/commonjs.html](http://javascript.ruanyifeng.com/nodejs/commonjs.html)

## RequireJS和SeaJS

`RequireJS`由James Burke创建，他也是AMD规范的创始人。

`define`方法用于定义模块，`RequireJS`要求每个模块放在一个单独的文件里。

`RequireJS` 和 `Sea.js` 都是模块加载器，倡导模块化开发理念，核心价值是让 JavaScript 的模块化开发变得简单自然。

`SeaJS`与`RequireJS`最大的区别:

`SeaJS对`模块的态度是懒执行, 而`RequireJS`对模块的态度是预执行

不明白？看这篇图文并茂的文章吧：[http://www.douban.com/note/283566440/](http://www.douban.com/note/283566440/)

`RequireJS API`:[http://www.requirejs.cn/docs/api.html](http://www.requirejs.cn/docs/api.html)

`RequireJS`的用法：[http://www.ruanyifeng.com/blog/2012/11/require_js.html](http://www.ruanyifeng.com/blog/2012/11/require_js.html)

## 为什么要用requireJS

试想一下，如果一个网页有很多的js文件，那么浏览器在下载该页面的时候会先加载js文件，从而停止了网页的渲染，如果文件越多，浏览器可能失去响应。其次，要保证js文件的依赖性，依赖性最大的模块（文件）要放在最后加载，当依赖关系很复杂的时候，代码的编写和维护都会变得困难。

RequireJS就是为了解决这两个问题而诞生的：

（1）实现js文件的异步加载，避免网页失去响应；

（2）管理模块之间的依赖性，便于代码的编写和维护。

RequireJS文件下载：http://www.requirejs.cn/docs/download.html

## AMD和CMD

`CMD`（Common Module Definition） 通用模块定义。该规范明确了模块的基本书写格式和基本交互规则。该规范是在国内发展出来的。*AMD是依赖关系前置，CMD是按需加载*。

在 CMD 规范中，一个模块就是一个文件。代码的书写格式如下：`define(factory);`

factory 为函数时，表示是模块的构造方法。执行该构造方法，可以得到模块向外提供的接口。factory 方法在执行时，默认会传入三个参数：require、exports 和 module：

```
define(function(require, exports, module) {

  // 模块代码

});
```

require是可以把其他模块导入进来的一个参数，而export是可以把模块内的一些属性和方法导出的。

CMD规范地址：https://github.com/seajs/seajs/issues/242

```
AMD 是 RequireJS 在推广过程中对模块定义的规范化产出。
CMD 是 SeaJS 在推广过程中对模块定义的规范化产出。
```

对于依赖的模块，*AMD 是提前执行，CMD 是延迟执行*。

```
AMD:提前执行（异步加载：依赖先执行）+延迟执行
CMD:延迟执行（运行到需加载，根据顺序执行）
```

CMD 推崇依赖就近，AMD 推崇依赖前置。

```
// CMD
define(function(require, exports, module) {
	var a = require('./a')
	a.doSomething()
	// 此处略去 100 行
	var b = require('./b') // 依赖可以就近书写
	b.doSomething()
	// ...
})

// AMD 默认推荐的是
define(['./a', './b'], function(a, b) { // 依赖必须一开始就写好
	a.doSomething()
	// 此处略去 100 行
	b.doSomething()
	...
})
```

另外一个区别是：

```
AMD: API根据使用范围有区别，但使用同一个api接口
CMD: 每个API的职责单一
```

AMD的优点是：异步并行加载，在AMD的规范下，同时异步加载是不会产生错误的。

CMD的机制则不同，这种加载方式会产生错误，如果能规范化模块内容形式，也可以

jquery1.7以上版本会自动模块化，支持AMD模式：主要是使用define函数，sea.js虽然是CommonJS规范，但却使用了define来定义模块, 所以jQuery已经自动模块化

```
seajs.config({

	'base':'/',

	'alias':{

		'jquery':'jquery.js'//定义jQuery文件

	}
});
```

`define`函数和`AMD`的`define`类似：

```
define(function(require, exports, module{

     //先要载入jQuery的模块

     var $ = require('jquery');

     //然后将jQuery对象传给插件模块

     require('./cookie')($);

     //开始使用 $.cookie方法

});
```

*AMD推荐的风格通过返回一个对象做为模块对象，CommonJS的风格通过对module.exports或exports的属性赋值来达到暴露模块对象的目的*。
