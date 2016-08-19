#2016/05/20

CommonJS: 应用在Nodejs, 是一种同步的模块机制, 写法如下:

```
var firstModule = require('module1');

// your code...

module.export = anotherModule;
```

AMD: 应用在浏览器, 是一种异步的模块机制, 写法如下:

```
define(['firstModule'], function (module) {
	// your code
	
	return anotherModule;
}
```