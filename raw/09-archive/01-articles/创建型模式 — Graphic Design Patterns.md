---
title: "创建型模式 — Graphic Design Patterns"
source: "https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/creational.html"
author:
published:
created: 2026-05-06
description:
tags:
  - "raw/01-articles"
---
## 创建型模式

创建型模式(Creational Pattern)对类的实例化过程进行了抽象，能够将软件模块中对象的创建和对象的使用分离。为了使软件的结构更加清晰，外界对于这些对象只需要知道它们共同的接口，而不清楚其具体的实现细节，使整个系统的设计更加符合单一职责原则。

创建型模式在创建什么(What)，由谁创建(Who)，何时创建(When)等方面都为软件设计者提供了尽可能大的灵活性。创建型模式隐藏了类的实例的创建细节，通过隐藏对象如何被创建和组合在一起达到使整个系统独立的目的。

**包含模式**

- 简单工厂模式（Simple Factory）
	重要程度：4 （5为满分）

**目录**

- [1\. 简单工厂模式( Simple Factory Pattern )](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/simple_factory.html)
	- [1.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/simple_factory.html#id2)
		- [1.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/simple_factory.html#id3)
		- [1.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/simple_factory.html#id4)
		- [1.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/simple_factory.html#id5)
		- [1.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/simple_factory.html#id6)
		- [1.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/simple_factory.html#id7)
		- [1.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/simple_factory.html#id8)
		- [1.8. 简单工厂模式的优点](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/simple_factory.html#id9)
		- [1.9. 简单工厂模式的缺点](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/simple_factory.html#id10)
		- [1.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/simple_factory.html#id11)
		- [1.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/simple_factory.html#id12)
		- [1.12. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/simple_factory.html#id13)
- [2\. 工厂方法模式(Factory Method Pattern)](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html)
	- [2.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html#id2)
		- [2.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html#id3)
		- [2.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html#id4)
		- [2.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html#id5)
		- [2.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html#id6)
		- [2.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html#id7)
		- [2.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html#id8)
		- [2.8. 工厂方法模式的优点](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html#id9)
		- [2.9. 工厂方法模式的缺点](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html#id10)
		- [2.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html#id11)
		- [2.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html#id12)
		- [2.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html#id13)
		- [2.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/factory_method.html#id14)
- [3\. 抽象工厂模式(Abstract Factory)](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html)
	- [3.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html#id2)
		- [3.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html#id3)
		- [3.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html#id4)
		- [3.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html#id5)
		- [3.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html#id6)
		- [3.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html#id7)
		- [3.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html#id8)
		- [3.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html#id9)
		- [3.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html#id10)
		- [3.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html#id11)
		- [3.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html#id12)
		- [3.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html#id13)
		- [3.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/abstract_factory.html#id16)
- [4\. 建造者模式](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html)
	- [4.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html#id3)
		- [4.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html#id4)
		- [4.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html#id5)
		- [4.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html#id6)
		- [4.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html#id7)
		- [4.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html#id8)
		- [4.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html#id9)
		- [4.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html#id10)
		- [4.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html#id11)
		- [4.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html#id12)
		- [4.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html#id13)
		- [4.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html#id14)
		- [4.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/builder.html#id15)
- [5\. 单例模式](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html)
	- [5.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html#id3)
		- [5.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html#id4)
		- [5.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html#id5)
		- [5.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html#id6)
		- [5.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html#id7)
		- [5.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html#id8)
		- [5.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html#id9)
		- [5.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html#id10)
		- [5.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html#id11)
		- [5.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html#id12)
		- [5.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html#id13)
		- [5.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html#id14)
		- [5.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/creational_patterns/singleton.html#id15)