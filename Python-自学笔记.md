【参考教程】廖雪峰的官方网站：[Python教程](https://www.liaoxuefeng.com/wiki/0014316089557264a6b348958f449949df42a6d3a2e542c000)

### 关于Python版本

Python主流2和3，主流建议使用3；

### 开发和学习环境

Python3.6可以直接下载，安装好后自带命令行交互工具，可以结合NotePad++等轻量级的编辑器来书写py文件，但是安装使用集成开发环境（IDE）或许对初学更有利，如PyCharm。
![pycharm:Python集成开发环境](imgs/pycharm.jpg)

### 如何快速入门

好的一套视频 + 好的在线文档 + 大量基础练习

> 其实任何一门编程语言的学习都大致分为三个阶段：即入门、进阶和高级；
> 入门阶段最好的就是掌握基础，理解和大量记忆是这个阶段的主要任务，而不是想着去做出一个什么具体有用或多么牛叉的程序。对于有其他编程语言基础的人，入门另外一门语言相对比完全的编程素人要简单的多，因为变量、常量、运算符、函数、判断、循环、面向对象乃至输入、输出那些基础的东西所有的语言都是相通、相似的，但是也有困扰那就是语法细节上的差异。

### 关于数组

Python数组list，秃瓢（tuple）元组不能改;字典键值花括号，set无值只存key;
下标、键值访元素，负数元素倒序访；append追加、remove删，还有insert任意（位置）加；
单len()个数del()删，for…in循环in判断；min()小马（max()）大，（多个list）可相加，重复乘数可输出；
切片截取好方法，

> 【对比学习】Python中的list其实就是其他语言中的数组，尤其跟JavaScript的数组有N多相似，包括处理的函数和提供的方法等等，字典相当于JS中的对象的写法（使用花括号+键、值对）和PHP中关联数组的概念。

### 关于函数

函数def前后空，

### 关于模块

一个py（文件）一模块,一个目录（文件夹）一个包；模块引入import,三方模块pip[^1];
[1].sdsadsad

> 请注意，每一个包目录下面都会有一个init__.py的文件，这个文件是必须存在的，否则，Python就把这个目录当成普通目录，而不是一个包。_init_.py可以是空文件，也可以有Python代码，因为__init.py本身就是一个模块，而它的模块名就是mycompany.

### 面向对象编程

面向对象Class，def（定义）init收属性，内置self指自己，

```javascript
class people(object):
    def __init__(self,name,sex):#接收和初始化属性
        self.name=name
        self.sex=sex
    def print_sex(self):
        print(self.name,"的性别是：",self.sex)

st1=people("张三","男")
st1.print_sex()
```

> 运行结果输出：
> 张三 的性别是： 男

### web开发

> Python下有许多款不同的 Web 框架。[Django](http://www.runoob.com/django/django-tutorial.html)是重量级选手中最有代表性的一位。许多成功的网站和APP都基于Django。
> Django是一个开放源代码的Web应用框架，由Python写成。
> Django遵守BSD版权，初次发布于2005年7月, 并于2008年9月发布了第一个正式版本1.0 。