# pyquery使用
学习Python基础爬虫的路上，遇到了正则表达式，但是貌似pyquery这种工具才是人用的。
> pyquery 是对 jQuery 的Python实现，比起使用正则，要方便得多

首先当然是安装
```shell
pip install pyquery
```
按照别人的代码练习一下：
## 三种HTML加载方式
###  通过字符串加载
```python
from pyquery import PyQuery as pq
html='''
<div>
    <ul>
         <li class="item-0">first item</li>
         <li class="item-1"><a href="link2.html">second item</a></li>
         <li class="item-0 active"><a href="link3.html"><span class="bold">third item</span></a></li>
         <li class="item-1 active"><a href="link4.html">fourth item</a></li>
         <li class="item-0"><a href="link5.html">fifth item</a></li>
     </ul>
 </div>
'''

doc = pq(html)
print(doc("li"))
```
输出如下：
```html
<li class="item-0">first item</li>
         <li class="item-1"><a href="link2.html">second item</a></li>
         <li class="item-0 active"><a href="link3.html"><span class="bold">third item</span></a></li>
         <li class="item-1 active"><a href="link4.html">fourth item</a></li>
         <li class="item-0"><a href="link5.html">fifth item</a></li>
```
### 通过URL加载
```python
from pyquery import PyQuery as pq

doc = pq(url="https://www.baidu.com/")
print(doc)
```
### 通过文件加载
```python
from pyquery import PyQuery as pq

doc = pq(filename="test.html")
print(doc)
```
## 遍历输出元素的文本
test.html:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>
<body>
    <ul>
        <li>1212</li>
        <li>22</li>
        <li>33</li>
        <li>44</li>
        <li>55</li>
    </ul>
</body>
</html>
```
py脚本
```python
from pyquery import PyQuery as pq

doc = pq(filename="test.html")
lis = doc("ul>li").items()
for li in lis:
    print(li.text())
```