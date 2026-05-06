---
title: "结构型模式 — Graphic Design Patterns"
source: "https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/structural.html"
author:
published:
created: 2026-05-06
description:
tags:
  - "clippings"
---
## 结构型模式

结构型模式(Structural Pattern)描述如何将类或者对 象结合在一起形成更大的结构，就像搭积木，可以通过 简单积木的组合形成复杂的、功能更为强大的结构。

结构型模式可以分为类结构型模式和对象结构型模式：

- 类结构型模式关心类的组合，由多个类可以组合成一个更大的

系统，在类结构型模式中一般只存在继承关系和实现关系。 - 对象结构型模式关心类与对象的组合，通过关联关系使得在一 个类中定义另一个类的实例对象，然后通过该对象调用其方法。 根据“合成复用原则”，在系统中尽量使用关联关系来替代继 承关系，因此大部分结构型模式都是对象结构型模式。

**包含模式**

**目录**

- [1\. 适配器模式](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html)
	- [1.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html#id3)
		- [1.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html#id4)
		- [1.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html#id5)
		- [1.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html#id6)
		- [1.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html#id7)
		- [1.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html#id8)
		- [1.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html#id9)
		- [1.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html#id10)
		- [1.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html#id11)
		- [1.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html#id12)
		- [1.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html#id13)
		- [1.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html#id14)
		- [1.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/adapter.html#id15)
- [2\. 桥接模式](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html)
	- [2.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html#id3)
		- [2.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html#id4)
		- [2.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html#id5)
		- [2.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html#id6)
		- [2.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html#id7)
		- [2.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html#id8)
		- [2.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html#id9)
		- [2.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html#id10)
		- [2.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html#id11)
		- [2.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html#id12)
		- [2.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html#id13)
		- [2.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html#id14)
		- [2.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/bridge.html#id15)
- [3\. 装饰模式](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html)
	- [3.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html#id3)
		- [3.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html#id4)
		- [3.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html#id5)
		- [3.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html#id6)
		- [3.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html#id7)
		- [3.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html#id8)
		- [3.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html#id9)
		- [3.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html#id10)
		- [3.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html#id11)
		- [3.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html#id12)
		- [3.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html#id13)
		- [3.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html#id14)
		- [3.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/decorator.html#id15)
- [4\. 外观模式](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html)
	- [4.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html#id3)
		- [4.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html#id4)
		- [4.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html#id5)
		- [4.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html#id6)
		- [4.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html#id7)
		- [4.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html#id8)
		- [4.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html#id9)
		- [4.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html#id10)
		- [4.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html#id11)
		- [4.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html#id12)
		- [4.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html#id13)
		- [4.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html#id14)
		- [4.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/facade.html#id15)
- [5\. 享元模式](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html)
	- [5.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html#id3)
		- [5.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html#id4)
		- [5.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html#id5)
		- [5.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html#id6)
		- [5.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html#id7)
		- [5.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html#id8)
		- [5.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html#id9)
		- [5.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html#id10)
		- [5.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html#id11)
		- [5.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html#id12)
		- [5.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html#id13)
		- [5.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html#id14)
		- [5.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/flyweight.html#id15)
- [6\. 代理模式](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html)
	- [6.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html#id3)
		- [6.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html#id4)
		- [6.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html#id5)
		- [6.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html#id6)
		- [6.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html#id7)
		- [6.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html#id8)
		- [6.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html#id9)
		- [6.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html#id10)
		- [6.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html#id11)
		- [6.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html#id12)
		- [6.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html#id13)
		- [6.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html#id14)
		- [6.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/structural_patterns/proxy.html#id15)