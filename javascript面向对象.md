# javascript面向对象

## 用构造函数生成实例(new + 构造函数)对象无法共享属性和方法

每一个实例对象，都有自己的属性和方法的副本。这不仅无法做到数据共享，也是极大的资源浪费。

```
function Dog(name){
	this.name = name;
	this.species = '犬科';
}

var dogA = new Dog('大毛'),
	dogB = new Dog('二毛');

dogA.species = '猫科';
console.log(dogB.species);
```

## 所有需要共享的属性和方法都放在prototype属性里面

```
function Dog(name){
	this.name = name;
}

Dog.prototype.species = '犬科';

var dogA = new Dog('大毛'),
	dogB = new Dog('二毛');

Dog.prototype.species = '猫科';
console.log(dogB.species);
```

## 继承

- 构造函数绑定

使用call或apply方法，将父对象的构造函数绑定在子对象上: `Animal.apply(this, arguments);`

```
function Cat(name,color){
　　Animal.apply(this, arguments);
　　this.name = name;
　　this.color = color;
}
var cat1 = new Cat("大毛","黄色");
alert(cat1.species); // 动物
```
