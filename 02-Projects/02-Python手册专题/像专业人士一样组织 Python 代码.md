---
date: 2026-03-25 16:26:20
status: done
excerpt: 学习组织代码结构，管理代码
tags:
  - python手册编写
alias:
---
# 像专业人士一样组织 Python 代码 🐍📦

**4 年前提交 · Python**

> “每花一分钟做整理，就能节省一小时。”  
> —— 本杰明·富兰克林

Python 与像 C# 或 Java 这样的语言不同。在那些语言里，通常会强制要求**类名与文件名一致**。

Python 是我接触过**最灵活的语言之一**。但**过度的灵活往往会增加做出糟糕设计决策的概率**。

例如：

- 想把所有类写在一个 `main.py` 里？可以运行。
    
- 想读取系统环境变量？直接在那里读取。
    
- 想修改函数行为？用一个装饰器就行。
    

这些实现方式都很简单，但如果设计不当，最终可能会导致**代码极难维护**。

当然，如果你清楚自己在做什么，这些灵活性并不是坏事。

在本章中，我将介绍一些**在不同公司、与不同团队合作过程中总结出来的实践经验**。

---

# 🌳 组织你的 Python 项目结构

首先关注：

- 目录结构
    
- 文件命名
    
- 模块组织
    

我建议把**所有模块代码放在 `src` 目录中**，测试代码与其并列：

```
<project>
├── src
│   ├── <module>/*
│   │    ├── __init__.py
│   │    └── many_files.py
│   │
│   └── tests/*
│        └── many_tests.py
│
├── .gitignore
├── pyproject.toml
└── README.md
```

其中 `<module>` 是你的**主模块**。

如果不确定模块名，可以考虑：

- 用户通过 `pip` 安装时会使用什么名字
    
- 代码中希望如何 `import`
    

通常它与项目名相同，但**不是强制规则**。

---

# 🎯 为什么要使用 `src` 目录

我见过很多不同的项目结构。

有些项目**没有 `src` 目录**，代码直接散落在项目根目录，例如：

```
non_recommended_project
├── <module_a>/*
│     ├── __init__.py
│     └── many_files.py
│
├── .gitignore
│
├── tests/*
│    └── many_tests.py
│
├── pyproject.toml
│
├── <module_b>/*
│     ├── __init__.py
│     └── many_files.py
│
└── README.md
```

这样做的问题：

- IDE 按字母排序后会变得很混乱
    
- 项目结构不集中
    

`src` 目录的核心目的：

**把实际运行的代码集中在一个地方**，而：

- CI/CD 配置
    
- 项目配置
    
- 文档
    
- 元数据
    

都放在外层。

唯一缺点是：

默认情况下，你**不能直接 import 模块**，需要先把项目安装到环境中。

（稍后会讨论如何解决。）

---

# 🏷️ 如何命名文件

## 规则 1：Python 中其实没有“文件”

很多初学者的困惑来源于这里。

在 Python 中，如果一个目录里有 `__init__.py`：

它其实是一个 **模块包（package）**。

因此：

**不要把它看作文件集合，而是一个命名空间（namespace）。**

一个模块里可能包含：

- 函数
    
- 类
    
- 常量
    
- 或者这些的任意组合
    

---

## 规则 2：相关内容放在一起

在一个模块中有**多个类是完全正常的**。

只要这些类属于同一业务领域。

只有当：

- 模块变得太大
    
- 关注点不同
    

才需要拆分模块。

很多人认为一个类一个文件是最佳实践，其实这是受到 **Java / C# 的影响**。

Python 并不需要这样。

---

## 规则 3：模块默认使用复数

经验法则：

**模块名用复数，并按业务领域命名。**

例如：

- `orders`
    
- `users`
    
- `products`
    

但也有例外，例如：

- `core`
    
- `main.py`
    

如果不确定，优先使用**复数命名**。

---

# 🔎 模块命名真实案例

我曾经写过一个 **Google Maps 爬虫项目**。

结构如下：

```
gmaps_crawler
├── src
│   └── gmaps_crawler
│        ├── __init__.py
│        ├── config.py
│        ├── drivers.py
│        ├── entities.py
│        ├── exceptions.py
│        ├── facades.py
│        ├── main.py
│        └── storages.py
│
├── .gitignore
├── pyproject.toml
└── README.md
```

这里有两个**单数例外**：

- `config.py`
    
- `main.py`
    

使用时会很自然：

```python
from gmaps_crawler.storages import get_storage
from gmaps_crawler.entities import Place
from gmaps_crawler.exceptions import CantEmitPlace
```

使用复数模块名的优点：

- 不会太碎（每个类一个文件）
    
- 以后可以轻松拆分模块
    
- 很容易猜到模块里有什么内容
    

---

# 🔖 类、函数和变量命名

命名确实困难。

但如果遵循规则，就会简单很多。

---

# 👊 函数和方法应该是“动词”

函数表示**行为或动作**。

例如：

```python
def get_orders():
    ...

def acknowledge_event():
    ...

def get_delivery_information():
    ...

def publish():
    ...
```

不好的例子：

```python
def email_send():
    ...

def api_call():
    ...

def specific_stuff():
    ...
```

这些名字不清楚函数的行为。

例如：

```python
email_send.title = "title"
email_send.dispatch()
```

会让人误解。

例外情况：

- `main()` 函数
    
- `@property` 方法
    

---

# 🐶 变量和常量应该是名词

变量必须是**名词**，而不是动词。

好的例子：

```python
plane = Plane()
customer_id = 5
KEY_COMPARISON = "abc"
```

不好的例子：

```python
fly = Plane()
get_customer_id = 5
COMPARE_KEY = "abc"
```

如果变量是集合，要使用**复数**：

```python
planes: list[Plane] = [Plane()]
customer_ids: set[int] = {5, 12, 22}
KEY_MAP: dict[str, str] = {"123": "abc"}
```

字典一般保持单数。

---

# 🏛️ 类命名

类应该是**自解释的名词**。

必要时可以使用后缀，例如：

- Service
    
- Strategy
    
- Middleware
    

但只在确实需要时使用。

类名必须使用**单数**。

因为类实例是一个对象。

---

## 业务实体类

直接用业务名词：

- `Order`
    
- `Sale`
    
- `Store`
    
- `Restaurant`
    

---

## 后缀示例

假设有一个负责发送邮件的类。

如果叫：

```
Email
```

会让人以为它是一个数据实体。

例如：

```python
email = Email()
email.title = "Title"
email.body = create_body()
email.send_to = "user@email.com"
```

正确的命名：

- `EmailSender`
    
- `EmailService`
    

---

# 🐪 命名风格（Casing）

遵循以下规范：

|类型|公共|内部|
|---|---|---|
|包|lower_with_under||
|模块|lower_with_under.py||
|类|CapWords||
|函数|lower_with_under()|_lower_with_under()|
|常量|ALL_CAPS|_ALL_CAPS|

---

# ⚠️ 关于“私有方法”

有些人认为：

```
__method()
```

就是私有方法。

实际上 Python 不是这样设计的。

Python 设计哲学：

> “我们都是自觉的成年人。”

如果你知道某方法不应该调用，那就不要调用。

如果你非要调用，也总有办法。

因此：

**私有方法只需要一个 `_` 前缀。**

例如：

```
_private_method()
```

---

# ↪️ 什么时候用函数，什么时候用类？

这是一个常见问题。

如果模块设计清晰，**函数已经足够组织代码**。

例如：

```python
from gmaps_crawler import storages

storages.get_storage()
storages.save_to_storage()
```

有时模块中会出现**功能子集**。

这时使用类更合适。

---

### 示例

假设 `storages` 模块里有 4 个函数：

```python
def format_for_debug(data):
    ...

def save_debug(data):
    formatted = format_for_debug(data)
    print(formatted)

def create_s3(bucket):
    ...

def save_s3(data):
    s3 = create_s3("bucket")
```

可以发现两个功能组：

- debug 存储
    
- S3 存储
    

于是可以改成：

```python
class DebugStorage:

    def format_for_debug(self, data):
        ...

    def save_debug(self, data):
        formatted = self.format_for_debug(data)
        print(formatted)


class S3Storage:

    def create_s3(self, bucket):
        ...

    def save_s3(self, data):
        s3 = self.create_s3("bucket")
```

经验法则：

**先写函数 → 需要分组时再引入类**

---

# 🚪 创建模块入口

每个应用都应该有**入口模块**。

例如：

```python
def execute_main():
    ...

if __name__ == "__main__":
    execute_main()
```

这样：

- 被 import 时不会执行
    
- 只有运行脚本时才执行
    

---

# 使用 `-m` 运行模块

很多 Python 工具支持：

```
python -m pytest
python -m flake8
python -m black
```

要实现这一点，需要在模块中添加：

```
__main__.py
```

例如：

```
<project>
├── src
│   ├── example_module
│   │    ├── __init__.py
│   │    ├── __main__.py
│   │    └── many_files.py
│
│   └── tests
```

同时在 `__main__.py` 中仍然需要：

```python
if __name__ == "__main__":
```

安装模块后，就可以运行：

```
python -m example_module
```

---

