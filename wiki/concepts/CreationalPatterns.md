---
title: "CreationalPatterns"
type: concept
tags: [设计模式, 创建型模式, GoF]
sources: [raw/01-articles/创建型模式 — Graphic Design Patterns.md]
last_updated: 2026-05-06
---

## 定义

**创建型模式**（Creational Pattern）是对类的实例化过程进行抽象的设计模式，它将软件模块中**对象的创建**和**对象的使用**分离。通过隐藏对象如何被创建和组合在一起的细节，使整个系统独立于对象的创建、组合和表示方式，从而更加符合**单一职责原则**。

创建型模式在**创建什么(What)**、**由谁创建(Who)**、**何时创建(When)** 等方面为软件设计者提供了尽可能大的灵活性。

## 核心思想

- **封装变化**：将系统中易变的部分（对象的创建逻辑）封装起来
- **面向接口编程**：外界只需知道对象的共同接口，不需要知道具体实现细节
- **降低耦合**：将对象的创建和使用解耦

## 包含的 5 种模式

| 模式 | 中文名称 | 核心区别 | 重要程度 |
|------|----------|----------|----------|
| [[SimpleFactoryPattern]] | 简单工厂模式 | 一个工厂类根据参数创建产品 | ★★★★ |
| [[FactoryMethodPattern]] | 工厂方法模式 | 将实例化延迟到子类 | ★★★★★ |
| [[AbstractFactoryPattern]] | 抽象工厂模式 | 创建产品族 | ★★★★★ |
| [[BuilderPattern]] | 建造者模式 | 分步构建复杂对象 | ★★★★ |
| [[SingletonPattern]] | 单例模式 | 确保唯一实例 | ★★★★ |

## 模式演进关系

```
简单工厂模式
    ↓ （引入多态性，克服违反开闭原则的缺点）
工厂方法模式
    ↓ （应对多产品等级结构需求）
抽象工厂模式
```

与抽象工厂相对的，还有建造者模式——前者生产**产品族**（多个不同产品），后者组装**完整产品**（单个复杂对象）。

## 关联连接

- [[SimpleFactoryPattern]] — 简单工厂模式
- [[FactoryMethodPattern]] — 工厂方法模式
- [[AbstractFactoryPattern]] — 抽象工厂模式
- [[BuilderPattern]] — 建造者模式
- [[SingletonPattern]] — 单例模式
- [[摘要-graphic-design-patterns-overview]] — 来源：创建型模式概述
- [[摘要-创建型模式]] — 来源：创建型模式综合对比摘要
