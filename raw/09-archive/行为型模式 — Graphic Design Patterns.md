---
title: "行为型模式 — Graphic Design Patterns"
source: "https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/behavioral.html"
author:
published:
created: 2026-05-06
description:
tags:
  - "clippings"
---
## 行为型模式

行为型模式(Behavioral Pattern)是对在不同的对象之间划分责任和算法的抽象化。

行为型模式不仅仅关注类和对象的结构，而且重点关注它们之间的相互作用。

通过行为型模式，可以更加清晰地划分类与对象的职责，并研究系统在运行时实例对象 之间的交互。在系统运行时，对象并不是孤立的，它们可以通过相互通信与协作完成某些复杂功能，一个对象在运行时也将影响到其他对象的运行。

行为型模式分为类行为型模式和对象行为型模式两种：

- 类行为型模式：类的行为型模式使用继承关系在几个类之间分配行为，类行为型模式主要通过多态等方式来分配父类与子类的职责。
- 对象行为型模式：对象的行为型模式则使用对象的聚合关联关系来分配行为，对象行为型模式主要是通过对象关联等方式来分配两个或多个类的职责。根据“合成复用原则”，系统中要尽量使用关联关系来取代继承关系，因此大部分行为型设计模式都属于对象行为型设计模式。

**包含模式**

- 迭代器模式(Iterator)
	重要程度：5
- 中介者模式(Mediator)
	重要程度：2
- 备忘录模式(Memento)
	重要程度：2
- 观察者模式(Observer)
	重要程度：5
- 状态模式(State)
	重要程度：3
- 策略模式(Strategy)
	重要程度：4
- 模板方法模式(Template Method)
	重要程度：3
- 访问者模式(Visitor)
	重要程度：1

**目录**

- [1\. 命令模式](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html)
	- [1.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html#id3)
		- [1.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html#id4)
		- [1.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html#id5)
		- [1.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html#id6)
		- [1.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html#id7)
		- [1.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html#id8)
		- [1.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html#id9)
		- [1.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html#id10)
		- [1.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html#id11)
		- [1.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html#id12)
		- [1.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html#id13)
		- [1.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html#id14)
		- [1.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/command.html#id15)
- [2\. 中介者模式](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html)
	- [2.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html#id3)
		- [2.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html#id4)
		- [2.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html#id5)
		- [2.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html#id6)
		- [2.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html#id7)
		- [2.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html#id8)
		- [2.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html#id9)
		- [2.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html#id10)
		- [2.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html#id11)
		- [2.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html#id12)
		- [2.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html#id13)
		- [2.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html#id14)
		- [2.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/mediator.html#id15)
- [3\. 观察者模式](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html)
	- [3.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html#id3)
		- [3.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html#id4)
		- [3.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html#id5)
		- [3.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html#id6)
		- [3.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html#id7)
		- [3.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html#id8)
		- [3.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html#id9)
		- [3.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html#id10)
		- [3.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html#id11)
		- [3.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html#id12)
		- [3.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html#id13)
		- [3.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html#id14)
		- [3.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/observer.html#id15)
- [4\. 状态模式](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html)
	- [4.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html#id3)
		- [4.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html#id4)
		- [4.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html#id5)
		- [4.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html#id6)
		- [4.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html#id7)
		- [4.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html#id8)
		- [4.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html#id9)
		- [4.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html#id10)
		- [4.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html#id11)
		- [4.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html#id12)
		- [4.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html#id13)
		- [4.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html#id14)
		- [4.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/state.html#id15)
- [5\. 策略模式](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html)
	- [5.1. 模式动机](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html#id3)
		- [5.2. 模式定义](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html#id4)
		- [5.3. 模式结构](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html#id5)
		- [5.4. 时序图](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html#id6)
		- [5.5. 代码分析](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html#id7)
		- [5.6. 模式分析](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html#id8)
		- [5.7. 实例](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html#id9)
		- [5.8. 优点](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html#id10)
		- [5.9. 缺点](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html#id11)
		- [5.10. 适用环境](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html#id12)
		- [5.11. 模式应用](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html#id13)
		- [5.12. 模式扩展](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html#id14)
		- [5.13. 总结](https://design-patterns.readthedocs.io/zh-cn/latest/behavioral_patterns/strategy.html#id15)