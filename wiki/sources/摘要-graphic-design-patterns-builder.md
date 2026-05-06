---
title: "摘要-graphic-design-patterns-builder"
type: source
tags: [设计模式, 创建型模式, 建造者模式]
sources: [raw/01-articles/4. 建造者模式 — Graphic Design Patterns.md]
last_updated: 2026-05-06
---

## 核心摘要

建造者模式(Builder Pattern)将一个复杂对象的构建与它的表示分离，使得同样的构建过程可以创建不同的表示。它属于对象创建型模式。包含四个角色：抽象建造者(Builder)定义创建各部件的抽象接口、具体建造者(ConcreteBuilder)实现各部件构造和装配方法、指挥者(Director)负责控制产品的生成过程、产品(Product)是被构建的复杂对象。通过将复杂对象的构建步骤分解在不同方法中，使得同样的构建过程可以产生不同的产品表现。

### 模式结构图
![[Builder.jpg]]

### 时序图
![[seq_Builder.jpg]]

### 代码示例（C++）

```cpp
// 指挥者控制建造过程
Product* Director::constuct(){
    m_pbuilder->buildPartA();
    m_pbuilder->buildPartB();
    m_pbuilder->buildPartC();
    return m_pbuilder->getResult();
}

// 具体建造者定义不同风格的部件
void ConcreteBuilder::buildPartA(){
    m_prod->setA("A Style ");
}
void ConcreteBuilder::buildPartB(){
    m_prod->setB("B Style ");
}
```

### 实例：KFC 套餐
套餐是复杂对象，包含主食（汉堡、鸡肉卷等）和饮料（果汁、可乐等），服务员根据顾客要求逐步装配。
![[KFCBuilder.jpg]]

### 运行结果
![[Builder_run.jpg]]

### 优缺点
- **优点**：客户端不必知道产品内部组成细节，将产品本身与创建过程解耦；可精细控制创建过程；符合开闭原则
- **缺点**：产品间需有较多共同点（组成部分相似）；产品内部变化复杂时需定义大量具体建造者类

### 适用场景
- 需要生成的产品对象有复杂的内部结构和多个成员属性
- 产品对象的属性相互依赖，需要指定生成顺序
- 隔离复杂对象的创建和使用，相同的创建过程可创建不同产品

### 与抽象工厂模式的比较
- 抽象工厂模式 = **汽车配件生产工厂**（生产产品族）
- 建造者模式 = **汽车组装工厂**（返回完整产品）

## 关联连接

- [[BuilderPattern]] — 建造者模式概念
- [[AbstractFactoryPattern]] — 抽象工厂模式（对比）
- [[CreationalPatterns]] — 创建型模式
