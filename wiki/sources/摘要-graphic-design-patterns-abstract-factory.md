---
title: "摘要-graphic-design-patterns-abstract-factory"
type: source
tags: [设计模式, 创建型模式, 抽象工厂模式]
sources: [raw/01-articles/3. 抽象工厂模式(Abstract Factory) — Graphic Design Patterns.md]
last_updated: 2026-05-06
---

## 核心摘要

抽象工厂模式(Abstract Factory Pattern)又称 Kit 模式，属于对象创建型模式。它提供一个创建一系列相关或相互依赖对象的接口，而无须指定它们具体的类。与工厂方法模式最大的区别在于：工厂方法模式针对单个产品等级结构，而抽象工厂模式面对多个产品等级结构，一个工厂等级结构可以负责多个不同产品等级结构中的产品对象的创建。引入**产品等级结构**和**产品族**两个概念：产品等级结构即产品的继承结构，产品族指由同一个工厂生产的位于不同产品等级结构中的一组产品。

### 模式结构图
![[AbatractFactory.jpg]]

### 时序图
![[seq_AbatractFactory.jpg]]

### 代码示例（C++）

```cpp
// 使用具体工厂1创建产品族
AbstractFactory * fc = new ConcreteFactory1();
AbstractProductA * pa = fc->createProductA();
AbstractProductB * pb = fc->createProductB();
pa->use();
pb->eat();

// 切换具体工厂2获得不同产品族
AbstractFactory * fc2 = new ConcreteFactory2();
AbstractProductA * pa2 = fc2->createProductA();
AbstractProductB * pb2 = fc2->createProductB();
```

### 运行结果
![[AbatractFactory_run.jpg]]

### 优缺点
- **优点**：隔离具体类的生成，保证客户端始终使用同一产品族对象，增加新工厂和产品族方便
- **缺点**：增加新的产品等级结构困难（需修改抽象工厂和所有具体工厂），"开闭原则"呈倾斜性

### 适用场景
- 系统中有多于一个的产品族，每次只使用其中某一产品族
- 属于同一产品族的产品将一起使用
- 系统需更换界面主题（按钮、文本框、背景色等一起改变）

### 模式退化路径
抽象工厂 →（单一产品等级结构）→ 工厂方法模式 →（工厂合并、静态方法）→ 简单工厂模式

## 关联连接

- [[AbstractFactoryPattern]] — 抽象工厂模式概念
- [[FactoryMethodPattern]] — 工厂方法模式（退化形态）
- [[SimpleFactoryPattern]] — 简单工厂模式（退化形态）
- [[CreationalPatterns]] — 创建型模式
