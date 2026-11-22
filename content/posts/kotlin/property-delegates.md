---
title: 'Kotlin 属性委托 Property Delegates 写法笔记'
date: '2026-11-20T13:04:09+08:00'
draft: false
lastmod: '2026-11-20T13:04:09+08:00'

categories: ['Kotlin']
tags: ['Kotlin', '属性委托']

cover: "/images/posts/pexels-cor-meenderinck-2164774200-40161164.jpg"

showtoc: true
comments: true

keywords: ['Kotlin', '属性委托', 'lazy', 'observable', 'vetoable', 'notNull']
---

只是记录 `Kotlin` 中属性委托（**Property Delegates**）的手动实现写法，以及 Kotlin 内置的一些属性委托类型。

<!--more-->

在学习 `Kotlin` 的属性委托之前，我们需要先了解为什么需要属性委托？

先看下面例子：

```kotlin
class Person {
    var name: String = "Tom"
}
```

如果我们需要在：

- `person.name` 读取属性
- `person.name = "Jack"` 修改属性

时加一下其它操作就需要**自定义 Getter / Setter（访问器）**，如果这个操作在很多类中都会用到，那么在类中定义自定义 **自定义 Getter / Setter（访问器）** 就会很繁琐，并且会出现大量同类操作，这时就可以用属性委托。我们创建一个委托对象

## 委托对象

下面时一个使用委托的这些的代码：

```kotlin
class Person {
    var name: String by Delegate()
}
```

`Delegate` 是我们自定义的类，也可以叫做其它名字。这样我们在读取设置 name 时相关的操作时会委托给给 Delegate() 创建出的对象执行。

下面来看看这个 `Delegate` 类长什么样：

```kotlin
import kotlin.reflect.KProperty

class Delegate {
    private var name: String = ""
    operator fun getValue(
        thisRef: Any?,
        property: KProperty<*>
    ): String {
        println("name: $name")
        return name
    }

    operator fun setValue(
        thisRef: Any?,
        property: KProperty<*>,
        value: String
    ) {
        println("新值：$value")
        this.name = value
    }
}
```

`operator` 修饰符是 `kotlin` 用于 `person.name` 和 `person.name = "Jack"` 这种获取和设置映射到  `getValue` 和 `setValue` 的关键字。

> [!tip]
> 例如：`operator fun plus(other: Foo): Foo`
> 将能使用 `a` +`b` 这样操作 `Foo` 对象了

### thisRef

`thisRef` 就是调用委托对象的 getValue/setValue 方法的对象，如例子中的 `person`。

### property

`property: KProperty<*>` : 表示当前被委托的属性的元信息，通过 `property.name` 就能获取委托对象访问哪个属性，如：property.name 就是 "name"。 

现在我们就可以测试：

```kotlin
fun main() {
    val person = Person()

    println(person.name)

    person.name = "Jack"

    println(person.name)
}
```

输出：

```txt
name: 

新值：Jack
name: Jack
Jack
```

看到这里我们就知道属性委托的作用了，就是给属性增加各种操作，有 `Delegate` 我们就可以在任意需要这个功能的地方将属性委托给 `Delegate` 了。

## Kotlin 标准库中的属性委托

实际开发中我们可以优先使用 Kotlin 为我们提供现成 属性委托类型：

- `lazy`
- `Delegates.observable`
- `Delegates.vetoable`
- `Delegates.notNull`


### lazy 延迟初始化属性委托

`lazy` 这个委托可以使我们的类在执相关操作的时候才执行初始化：

```kotlin
class Database {
    init {
        println("Database 初始化了")
    }

    fun query() {
        println("查询数据库")
    }
}
```

非委托：
```kotlin
class Person {
    val database = Database()
}
```

委托：
```kotlin
class Person {
    val database by lazy {
        Database()
    }
}
```

```kotlin
fun main() {
    val person = Person()

    println("Person 创建完成")

    person.database.query()

    person.database.query()
}
```

非委托的输出会立即输出：

```txt
Database 初始化了
```

委托的输出：

```txt
Person 创建完成
Database 初始化了
查询数据库
查询数据库
```




### Delegates.observable 观察属性委托

先看下面两段代码：

没有用属性委托：
```kotlin
class Person {
    private var _name = "Tom"

    var name: String
        get() = _name
        set(value) {
            println("旧值：$_name，新值：$value")
            _name = value
        }
}
```
用了 Delegates.observable 属性委托：
```kotlin
import kotlin.properties.Delegates

class Person {
    var name: String by Delegates.observable("Tom") {
        property, oldValue, newValue ->

        println("${property.name}: $oldValue -> $newValue")
    }
}
```

|参数|	含义|
|---|---|
|`property`	|属性元信息|
|`oldValue`	|修改前的值|
|`newValue`	|修改后的值|

我们可以在 `Delegates.observable` 委托的事件函数中，拿到修改前后修改后的值，来做一些相关处理。


### vetoable 允许或拒绝属性修改

vetoable 可以根据条件决定是否接受新值。

例如，我们希望年龄只能在 0～150 之间：

```kotlin
import kotlin.properties.Delegates

class Person {
    var age: Int by Delegates.vetoable(18) {
        property, oldValue, newValue ->

        newValue in 0..150
    }
}
```

> [!tip]
> `vetoable` 的回调发生在属性真正更新之前。
> |委托|	回调时机|	能否拒绝修改|
> |---|---|---|
> |`observable`|	修改之后|	不能|
> |`vetoable`|	修改之前|	能|

### notNull：延迟赋值的非空属性

```kotlin
var name: String
```

`Kotlin` 不允许这样声明一个没有初始化值的普通非空成员属性。

但是，有时我们确实需要：
- 创建对象时不初始化。
- 后续某个时间再赋值。
- 使用时保证它不为空。
可以使用：

```kotlin
import kotlin.properties.Delegates

class Person {
    var name: String by Delegates.notNull()
}
```

这样如果在初始化前使用 `println(person.name)` 就会抛出异常，他不会自动提供默认值。
