## 数据存储和交换

### pickle - 对象序列化
pickle模块没有任何的安全保障, 因此在用在进程间通信或数据存储时需要小心
#### 编解码数据和字符串
`dumps()`将数据结构编码成string格式
```python
import pickle
import pprint

data = [{'a': 'A', 'b': 2, 'c': 3.0}]
print('DATA:', end=' ')
pprint.pprint(data)

data_string = pickle.dumps(data)
print('PICKLE: {!r}'.format(data_string))

# 输出
DATA: [{'a': 'A', 'b': 2, 'c': 3.0}]
PICKLE: b'\x80\x03]q\x00}q\x01(X\x01\x00\x00\x00bq\x02K\x02X\x01\x00\x00\x00aq\x03X\x01\x00\x00\x00Aq\x04X\x01\x00\x00\x00cq\x05G@\x08\x00\x00\x00\x00\x00\x00ua.'
```

`loads()`函数用于数据还原
```python
import pickle
import pprint

data1 = [{'a': 'A', 'b': 2, 'c': 3.0}]
print('BEFORE: ', end=' ')
pprint.pprint(data1)

data1_string = pickle.dumps(data1)

data2 = pickle.loads(data1_string)
print('AFTER : ', end=' ')
pprint.pprint(data2)

print('SAME? :', (data1 is data2))
print('EQUAL?:', (data1 == data2))

# 输出
BEFORE:  [{'a': 'A', 'b': 2, 'c': 3.0}]
AFTER :  [{'a': 'A', 'b': 2, 'c': 3.0}]
SAME? : False
EQUAL?: True
```

#### 流操作
`pickle.dump()`和`pickle.load()`可用于对流的操作
```python
import io
import pickle
import pprint


class SimpleObject:

    def __init__(self, name):
        self.name = name
        self.name_backwards = name[::-1]
        return


data = []
data.append(SimpleObject('pickle'))
data.append(SimpleObject('preserve'))
data.append(SimpleObject('last'))

# Simulate a file.
out_s = io.BytesIO()

# Write to the stream
for o in data:
    print('WRITING : {} ({})'.format(o.name, o.name_backwards))
    pickle.dump(o, out_s)
    out_s.flush()

# Set up a read-able stream
in_s = io.BytesIO(out_s.getvalue())

# Read the data
while True:
    try:
        o = pickle.load(in_s)
    except EOFError:
        break
    else:
        print('READ    : {} ({})'.format(
            o.name, o.name_backwards))

# 输出
WRITING : pickle (elkcip)
WRITING : preserve (evreserp)
WRITING : last (tsal)
READ    : pickle (elkcip)
READ    : preserve (evreserp)
READ    : last (tsal)
```

#### 重构对象时的问题
当使用pickle模块还原对象时, 要求对象所对应的类存在, 否则pickle不能重构此对象. 

#### unpick对象
不是所有的对象都能pickle. socket, 文件句柄, 数据库连接, 或是其他有状态的对象都不能pickle. 对象中不能pickle的属性可通过定义`__getstat()__`和`__setstate()__`来返回pickle对象的状态. 
`__getstat()__`在序列化时调用, `__setstat()__`在反序列化时调用. 
```python
import pickle


class State:

    def __init__(self, name):
        self.name = name

    def __repr__(self):
        return 'State({!r})'.format(self.__dict__)


class MyClass:

    def __init__(self, name):
        print('MyClass.__init__({})'.format(name))
        self._set_name(name)

    def _set_name(self, name):
        self.name = name
        self.computed = name[::-1]

    def __repr__(self):
        return 'MyClass({!r}) (computed={!r})'.format(
            self.name, self.computed)

    def __getstate__(self):
        state = State(self.name)
        print('__getstate__ -> {!r}'.format(state))
        return state

    def __setstate__(self, state):
        print('__setstate__({!r})'.format(state))
        self._set_name(state.name)


inst = MyClass('name here')
print('Before:', inst)

dumped = pickle.dumps(inst)

reloaded = pickle.loads(dumped)
print('After:', reloaded)

# 输出
MyClass.__init__(name here)
Before: MyClass('name here') (computed='ereh eman')
__getstate__ -> State({'name': 'name here'})
__setstate__(State({'name': 'name here'}))
After: MyClass('name here') (computed='ereh eman')
```

#### 循环引用
pickle支持对象间的循环引用, 因此不需要做什么特殊的处理. 

### shelve - 对象持久化存储
shelve使用类似于dictionary的API对对象进行pickle

```python
import shelve

with shelve.open('test_shelf.db') as s:
    existing = s['key1']

print(existing)

# 输出
{'string': 'Sample data', 'float': 9.5, 'int': 10}
```

#### 写回
`shelve.open()`默认不会对已存在的对象进行修改, 如果需要这样, 则需明确说明
```python
import shelve

with shelve.open('test_shelf.db', writeback=True) as s:
    print(s['key1'])
    s['key1']['new_value'] = 'this was not here before'

with shelve.open('test_shelf.db') as s:
    print(s['key1'])

# 输出
{'float': 9.5, 'string': 'Sample data', 'int': 10}
{'string': 'Sample data', 'new_value': 'this was not here before', 'float': 9.5, 'int': 10}
```

### dbm - unix的KV数据库
这个基本不常用, 没看了

### sqlite3 - 内嵌的关系数据库
一般我们使用sqlalchemy, 这个数据库基本不用了. 

### xml.etree.ElementTree - XML操作API

#### 解析XML文档
`parse()`函数接收一个xml文档, 返回一个ElementTree对象
`ElementTree.iter()`方法返回节点对象(node)迭代器
```python
from xml.etree import ElementTree
import pprint

with open('podcasts.opml', 'rt') as f:
    tree = ElementTree.parse(f)

for node in tree.iter():
    print(node.tag)
```

节点的`attrib`属性可获取节点属性
`ElementTree.findall()`方法返回匹配标签的节点

### csv - csv文件操作

#### 读

#### 写

##### 方言
csv模块提供了方言(dialect), 类似于配置参数
```python
import csv

print(csv.list_dialects())

# 输出
['excel-tab', 'unix', 'excel']
```

```python
csv.register_dialect('pipes', delimiter='|')

with open('testdata.pipes', 'r') as f:
    reader = csv.reader(f, dialect='pipes')
    for row in reader:
        print(row)
```

dialect参数配置如下:
![csv-dialect-parameters](attachment/img/7/csv-dialect-parameters.png) 