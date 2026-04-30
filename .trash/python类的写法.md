---
date: 2026-03-07 11:43:59
status: doing
excerpt: 为啥要做？做完后有何收获感想体会？
tags:
alias:
---
```python
class Student:
    """学生类，包含姓名和年龄，以及自我介绍的方法"""
    def __init__(self, name, age):
        self.name = name      # 实例属性
        self.age = age

    def introduce(self):
        print(f"大家好，我是{self.name}，今年{self.age}岁。")

# 使用类创建对象（实例）
stu1 = Student("小明", 18)     # 自动调用 __init__
stu2 = Student("小红", 17)

# 访问属性和调用方法
print(stu1.name)              # 输出：小明
stu2.introduce()              # 输出：大家好，我是小红，今年17岁。
```