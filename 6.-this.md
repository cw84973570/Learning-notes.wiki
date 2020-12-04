https://github.com/mqyqingfeng/Blog/issues/7

Reference是一个特殊类型，用于描述ECMAScript语言构造和类型。只存在于规范中的类型。

Reference由三个部分组成：
  base Value
  referenced name
  strict reference

GetBase: 返回reference的base Value.

IsPropertyReference: 简单来说如果base value是一个对象，返回true

GetValue: 返回具体的值。
