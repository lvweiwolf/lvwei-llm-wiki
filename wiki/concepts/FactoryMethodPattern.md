---
title: "FactoryMethodPattern"
type: concept
tags: [设计模式, 创建型模式, 工厂模式]
sources: [raw/01-articles/2. 工厂方法模式(Factory Method Pattern) — Graphic Design Patterns.md]
last_updated: 2026-05-06
---

## 定义

**工厂方法模式**（Factory Method Pattern）又称**工厂模式**、**虚拟构造器模式**（Virtual Constructor）或**多态工厂模式**（Polymorphic Factory），属于类创建型模式。工厂父类负责定义创建产品对象的公共接口，而工厂子类则负责生成具体的产品对象，将产品类的**实例化操作延迟到工厂子类中完成**。

## 模式结构

```
┌─────────────────┐       ┌─────────────────┐
│    Factory      │       │    Product      │
│  +factoryMethod()│◄─────►│                 │
└────────┬────────┘       └────────┬────────┘
         │ 继承                    │ 继承
    ┌────┴────┐               ┌────┴────┐
    ▼         ▼               ▼         ▼
┌────────┐ ┌────────┐   ┌────────┐ ┌────────┐
│FactoryA│ │FactoryB│   │ProductA│ │ProductB│
│+factory│ │+factory│   └────────┘ └────────┘
│ Method()│ │ Method()│
└────────┘ └────────┘
```

### 角色说明

- **Product（抽象产品）**：定义产品的接口
- **ConcreteProduct（具体产品）**：实现抽象产品接口，由对应的具体工厂创建
- **Factory（抽象工厂）**：声明工厂方法，返回一个产品对象（核心角色）
- **ConcreteFactory（具体工厂）**：实现工厂方法，返回具体产品类的实例

## 关键信息

### 与简单工厂模式的区别
简单工厂模式中工厂类包含必要的判断逻辑，新增产品需修改工厂代码；而工厂方法模式通过多态性，新增产品只需添加对应的具体工厂和具体产品类，**无需修改现有代码**，完全符合**开闭原则**。

### 优点
- 隐藏具体产品类将被实例化的细节
- 基于多态性设计，工厂可自主确定创建何种产品对象
- 增加新产品时无需修改现有系统，可扩展性强

### 缺点
- 新增产品时需要同时添加新的具体产品类和对应的具体工厂类，**成对增加**系统复杂度
- 引入抽象层增加了系统的抽象性和理解难度

### 适用环境
- 一个类不知道它所需要的对象的类
- 一个类通过其子类来指定创建哪个对象
- 将创建对象的任务委托给多个工厂子类中的某一个

### 实际应用
```js
Connection conn = DriverManager.getConnection("jdbc:...");
Statement statement = conn.createStatement();
ResultSet rs = statement.executeQuery("select * from UserInfo");
```

### 模式退化
当只有一个具体工厂类且工厂方法为静态时，**退化为简单工厂模式**。

## 关联连接

- [[SimpleFactoryPattern]] — 简单工厂模式（退化形态）
- [[AbstractFactoryPattern]] — 抽象工厂模式（进一步抽象，应对多产品等级结构）
- [[CreationalPatterns]] — 创建型模式总览
- [[摘要-graphic-design-patterns-factory-method]] — 来源：工厂方法模式原文
