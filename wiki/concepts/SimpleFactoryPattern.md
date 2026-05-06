---
title: "SimpleFactoryPattern"
type: concept
tags: [设计模式, 创建型模式, 工厂模式]
sources: [raw/01-articles/1. 简单工厂模式( Simple Factory Pattern ) — Graphic Design Patterns.md]
last_updated: 2026-05-06
---

## 定义

**简单工厂模式**（Simple Factory Pattern）又称**静态工厂方法模式**（Static Factory Method Pattern），属于类创建型模式。它专门定义一个工厂类，根据传入**参数**的不同返回不同类的实例，被创建的实例通常都具有共同的父类。

## 模式结构

```
┌─────────────────┐
│    Factory      │  ← 工厂角色：负责创建所有实例
│  +createProduct()│
└────────┬────────┘
         │ 返回
         ▼
┌─────────────────┐
│    Product      │  ← 抽象产品角色：公共接口
└────────┬────────┘
         │ 继承
    ┌────┴────┐
    ▼         ▼
┌────────┐ ┌────────┐
│ProductA│ │ProductB│  ← 具体产品角色
└────────┘ └────────┘
```

### 角色说明

- **Factory（工厂）**：负责实现创建所有实例的内部逻辑，通常提供静态方法
- **Product（抽象产品）**：所创建的所有对象的父类，描述公共接口
- **ConcreteProduct（具体产品）**：具体的创建目标，实现抽象产品接口

## 关键信息

### 优点
- 将对象的创建和对象本身业务处理分离，降低系统耦合度
- 客户端无需知道具体产品类的类名，只需知道对应参数
- 通过配置文件可在不修改客户端代码的情况下更换/增加新产品

### 缺点
- 工厂类集中了所有产品创建逻辑，职责过重
- 增加新产品需修改工厂类判断逻辑，违反**开闭原则**
- 增加了系统中类的个数
- 静态工厂方法导致工厂角色无法形成基于继承的等级结构

### 适用环境
- 工厂类负责创建的对象较少
- 客户端只知道传入参数，不关心创建细节

### 实际应用
- JDK 的 `DateFormat.getDateInstance()`
- Java 加密 `KeyGenerator.getInstance("DESede")`

## 关联连接

- [[FactoryMethodPattern]] — 工厂方法模式（克服了简单工厂违反开闭原则的问题）
- [[CreationalPatterns]] — 创建型模式总览
- [[摘要-graphic-design-patterns-simple-factory]] — 来源：简单工厂模式原文
