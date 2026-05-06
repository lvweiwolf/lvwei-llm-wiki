---
title: "摘要-graphic-design-patterns-simple-factory"
type: source
tags: [设计模式, 创建型模式, 简单工厂模式]
sources: [raw/01-articles/1. 简单工厂模式( Simple Factory Pattern ) — Graphic Design Patterns.md]
last_updated: 2026-05-06
---

## 核心摘要

简单工厂模式(Simple Factory Pattern)又称静态工厂方法模式，属于类创建型模式。它专门定义一个工厂类，根据传入参数的不同返回不同类的实例，被创建的实例通常具有共同的父类。该模式包含三个角色：工厂(Factory)负责创建逻辑、抽象产品(Product)定义公共接口、具体产品(ConcreteProduct)实现具体功能。优点是实现了对象的创建与使用分离，缺点是工厂类职责过重，新增产品需修改工厂逻辑，违反开闭原则。

### 模式结构图
![[SimpleFactory.jpg]]

### 时序图
![[seq_SimpleFactory.jpg]]

### 代码示例（C++）

工厂类根据参数创建不同产品：
```cpp
Product* Factory::createProduct(string proname){
    if ( "A" == proname ) {
        return new ConcreteProductA();
    }
    else if("B" == proname) {
        return new ConcreteProductB();
    }
    return NULL;
}
```

### 适用场景
- 工厂类负责创建的对象较少
- 客户端只知道传入参数，不关心对象创建细节

### 实际应用
- JDK 的 `DateFormat.getDateInstance()`
- Java 加密技术中的 `KeyGenerator.getInstance("DESede")`

## 关联连接

- [[SimpleFactoryPattern]] — 简单工厂模式概念
- [[CreationalPatterns]] — 创建型模式
- [[FactoryMethodPattern]] — 工厂方法模式（进一步抽象）
