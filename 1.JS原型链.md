https://github.com/mqyqingfeng/Blog/issues/2

prototype**指向**一个对象，该对象是调用该构造函数创建的**实例**的原型。每个实例都会从原型“继承”属性。

prototype不是原型，而是它指向原型。

构造函数的prototype指向原型。

原型有个constructor属性指向构造函数。

实例有个__proto__属性，指向原型，原型也有自己的__proto__属性，指向原型的原型，换句话说就是原型也是自己的原型的一个实例。

一直到Object的原型，即Object.prototype，Object原型的原型为null，即Object.prototype.__proto__为null。

这些相互关联的实例和原型构成的链状结构就是原型链。

__proto__并不真正的存在于prototype中，绝大部分浏览器都支持这个非标准的方法访问原型，相当于一个getter/setter

继承意味着复制操作，然而JS并不会复制对象的属性，而是只是在两个对象之间建立连接，委托的说法更准确些。

https://blog.crimx.com/2014/07/27/javascript-inheritance/

原型链适合用来继承方法，不适合用来继承属性，因为方法一般是公共的，而属性往往是个个实例间独立的。

function Person () {} Person.\_\_proto\_\_ === Function.prototype // true 说明Person是一个Function的实例。

