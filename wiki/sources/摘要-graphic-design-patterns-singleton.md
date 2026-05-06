---
title: "摘要-graphic-design-patterns-singleton"
type: source
tags: [设计模式, 创建型模式, 单例模式]
sources: [raw/01-articles/5. 单例模式 — Graphic Design Patterns.md]
last_updated: 2026-05-06
---

## 核心摘要

单例模式(Singleton Pattern)确保某一个类只有一个实例，且自行实例化并向整个系统提供这个实例。要点有三个：某个类只能有一个实例；必须自行创建该实例；必须自行向整个系统提供该实例。单例类拥有私有构造函数（防止外部实例化）、静态私有成员变量（存储唯一实例）和静态公有工厂方法（访问入口）。属于对象创建型模式。

### 模式结构图
![[Singleton.jpg]]

### 时序图
![[seq_Singleton.jpg]]

### 代码示例（C++）

```cpp
// 懒汉式单例模式
Singleton * Singleton::instance = NULL;

Singleton* Singleton::getInstance(){
    if (instance == NULL) {
        instance = new Singleton();
    }
    return instance;
}

void Singleton::singletonOperation(){
    cout << "singletonOperation" << endl;
}

// 客户端使用
Singleton * sg = Singleton::getInstance();
sg->singletonOperation();
```

### 运行结果
![[Singleton_run.jpg]]

### 优缺点
- **优点**：提供对唯一实例的受控访问；节约系统资源；允许可变数目的实例（扩展）
- **缺点**：缺少抽象层难以扩展；单例类职责过重（既当工厂又当产品）；滥用会导致连接池溢出等问题

### 适用场景
- 系统只需要一个实例对象（如唯一序列号生成器）
- 资源消耗太大只允许创建一个对象
- 客户调用类的单个实例只允许使用一个公共访问点

## 关联连接

- [[SingletonPattern]] — 单例模式概念
- [[CreationalPatterns]] — 创建型模式
