python
### 输入和输出
print() 意为输出，可以是各种类型数据，如果是算式会被计算出来
input（）输入，对象直接定义为字符串（可以在后面的程序中改变对象的类型）
>>> name = input('please enter your name:')
please enter your name:Mary
>>> print('hello',name)
hello Mary#在python交互模式中每一个命令会被单独执行（结果保留，影响后面的命令）利用文本编辑器在命令行模式下执行，可以在这里做出类似自动界面的效果

### 数据类型

- 整数
- 浮点数（小数）为按照科学记数法表示时，一个浮点数的小数点位置是可变的
- 字符串：以单引号'或双引号"括起来的任意文本，eg‘a’中 a为字符（串），‘’为标记方式（区分数据类型）
- 布尔代数：and or not 条件语句中对于><=等的判断 TRUE Flase 即布尔运算
- 空值（None）
- Flowchart and Sequence Diagram;
- list： 列表 可变的有序集合 
>>> a = [1, 2, 3]
    a[0]#a的第一个元素

- tuple :类似list 但其组成元素不可变
>>> b = (1, 2, 3)

- dict
- set
##### 数据的储存方式
计算机以二进制的方式储存数据，而对于字符串需要以编码的形式储存
- ASCII GB2312 et 
    针对一种或几种语言的编码方式
- Unicode把所有语言都统一到一套编码里
   两个byte（字节）{8个bit（比特）} 表示一个字符
- UTF-8编码把一个Unicode字符根据不同的数字大小编码成1-6个字节
内存使用Unicode 硬盘或传输使用UTF-8
 - 在使用文本编辑器编辑python的源代码时，需要确保使用UTF-8编码并在开头申明

```html
<# -*- coding: utf-8 -*-/#>
```
#### 字符串的处理
- 格式化输出（将字符串中某一部分设为变量其他部分固定下来）
 >>> 'Hello, %s' % 'world'
'Hello, world'
>>> 'Hi, %s, you have $%d.' % ('Michael', 1000000)
'Hi, Michael, you have $1000000.'

#### 函数
#####两种结构
- 条件判断：if语句

```html
 if <条件判断1>:   if a >0
    <执行1>           print(a)/ a = a + 1/ return a
elif <条件判断2>:# 当 <条件判断1> 被否定时，进行第二个判断
    <执行2>
elif <条件判断3>:
    <执行3>
else:
    <执行4>
```
- 循环： 
 - for语句
 ```html 
 sum = 0
for x in [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]:
    sum = sum + x
print(sum)
```
 - while语句
 ```python
n = 0#从n=0开始
while n < 10:#对n<10的所有n
    n = n + 1
    if n % 2 == 0: # 如果n是偶数，执行continue语句
        continue # continue语句会直接继续下一轮循环，后续的print()语句不会执行
    print(n)#73 74 76 三行是对n<10做的3个处理 （计数 判断 输出需要数据）
```
### 函数
####函数参数
```python
>>> def my_abs(x):         #定义函数 名称为：my_abs  参数为 x                             │
│...     if x >= 0:        #条件语句-对x分类处理                              │
│...         return x      #函数完毕，函数的结果为x（的值））                              │
│...     else:                                           │
│...         return -x     #情况2下函数完毕，函数的结果为-x                             │
│...                                                     │
│>>> my_abs(-9)            #直接调用这个函数，另x=-9                              │
│9                        #函数的结果为9（-x）【不对函数进行赋值，会直接计算出这个函数的结果】
```
```python
def my_abs(x):
    if not isinstance(x, (int, float)):#利用isinstance函数对x的类型进行检查  int（整数）float（浮点数）
        raise TypeError('bad operand type')#情况1 下的处理（报错）
    if x >= 0:
        return x     #return 如果缺失，某认为return None
    else:
        return -x
```

```python
import math

def move(x, y, step, angle=0):# move 函数包括四个参数，其中 angle默认为0
    nx = x + step * math.cos(angle)
    ny = y - step * math.sin(angle)
    return nx, ny #函数完毕，结果为nx ny的值     这个函数的结果其实是一个tuple  
	
	
r = move(a,b,c)#把函数的结果赋值于r
print (r)
(A,B)      #r是A和B组成的一个tuple
	
```
tips：！= 连用意为 不等于
 - 默认参数
Python函数在定义的时候，默认参数L的值就被计算出来了，即[]，因为默认参数L也是一个变量，它指向对象[]，每次调用该函数，如果改变了L的内容，则下次调用时，默认参数的内容就变了，不再是函数定义时的[]了。
 - 可变参数
```python
def clac（*numbers）# 参数numbers 为一个 tuple 内部元素个数不限
```
- 关键字参数
关键字参数允许你传入0个或任意个含参数名的参数，这些关键字（含参数名的）参数在函数内部自动组装为一个dict


