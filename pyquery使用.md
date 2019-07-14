# pyquery使用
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
