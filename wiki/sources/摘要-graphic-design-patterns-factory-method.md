---
title: "摘要-graphic-design-patterns-factory-method"
type: source
tags: [设计模式, 创建型模式, 工厂方法模式]
sources: [raw/01-articles/2. 工厂方法模式(Factory Method Pattern) — Graphic Design Patterns.md]
last_updated: 2026-05-06
---

## 核心摘要

工厂方法模式(Factory Method Pattern)又称工厂模式、虚拟构造器模式或多态工厂模式，属于类创建型模式。它通过定义一个抽象的工厂父类负责声明创建产品的公共接口，将具体实例化操作延迟到工厂子类中完成。包含四个角色：抽象产品(Product)、具体产品(ConcreteProduct)、抽象工厂(Factory)、具体工厂(ConcreteFactory)。克服了简单工厂模式违反开闭原则的缺点，在增加新产品时只需添加对应的具体工厂和具体产品类，无需修改现有代码。

### 模式结构图
![[FactoryMethod.jpg]]

### 时序图
![[seq_FactoryMethod.jpg]]

### 代码示例（C++）

具体工厂实现工厂方法：
```cpp
Product* ConcreteFactory::factoryMethod(){
    return new ConcreteProduct();
}
```

客户端使用：
```cpp
Factory * fc = new ConcreteFactory();
Product * prod = fc->factoryMethod();
prod->use();
```

### 实例：日志记录器
支持多种日志记录方式（文件记录、数据库记录），用户可根据需求动态选择。
![[loger.jpg]]
![[seq_loger.jpg]]

### 适用场景
- 一个类不知道它所需要的对象的类
- 一个类通过其子类来指定创建哪个对象
- 将创建对象的任务委托给多个工厂子类中的某一个

### 实际应用
JDBC 中的工厂方法：
```js
Connection conn = DriverManager.getConnection("jdbc:microsoft:sqlserver://...");
Statement statement = conn.createStatement();
ResultSet rs = statement.executeQuery("select * from UserInfo");
```

### 模式退化
当只有一个具体工厂且工厂方法为静态时，退化为简单工厂模式。

## 关联连接

- [[FactoryMethodPattern]] — 工厂方法模式概念
- [[SimpleFactoryPattern]] — 简单工厂模式（前身）
- [[AbstractFactoryPattern]] — 抽象工厂模式（进一步抽象）
- [[CreationalPatterns]] — 创建型模式
