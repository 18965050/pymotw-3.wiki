## 数据结构

python拥有些标准的数据结构, 比如list, tuple, dict, set等等. 除此之外, 标准库还提供了很多很多功能强大的模块或对象

- enum模块: 提供了对`enumeration`类型的实现, 具有迭代和比较功能. 

- collections模块: 包括Deque(双向队列, 允许从尾部添加或删除元素); defaultdict(当key不存在时提供默认值);OrderedDict(记住放入序列中的元素顺序); namedtuple(对tuple中的每个元素添加name属性)

- array模块: 对于大数据, 使用array会比list更加有效. 因为array限定为单一数据类型, 因此比list更节省内存使用. 

- heapq: 排序放置在队列中元素的顺序. 

- bisect: 使用二分查询

- queue: 线程安全的队列操作. `multiprocessing`包括另一个版本的Queue用于进程间的数据通信, 让多线程变为多进程更加的简单

- struct: 数据解码(反序列化)

### enum
enum作为枚举类型, 用于替换程序中的常量定义

#### 创建
```python
import enum


class BugStatus(enum.Enum):

    new = 7
    incomplete = 6
    invalid = 5
    wont_fix = 4
    in_progress = 3
    fix_committed = 2
    fix_released = 1


print('\nMember name: {}'.format(BugStatus.wont_fix.name))
print('Member value: {}'.format(BugStatus.wont_fix.value))
```   

### 迭代
```python
import enum


class BugStatus(enum.Enum):

    new = 7
    incomplete = 6
    invalid = 5
    wont_fix = 4
    in_progress = 3
    fix_committed = 2
    fix_released = 1


for status in BugStatus:
    print('{:15} = {}'.format(status.name, status.value))
```

### 比较
```python
import enum


class BugStatus(enum.Enum):

    new = 7
    incomplete = 6
    invalid = 5
    wont_fix = 4
    in_progress = 3
    fix_committed = 2
    fix_released = 1


actual_state = BugStatus.wont_fix
desired_state = BugStatus.fix_released

print('Equality:',
      actual_state == desired_state,
      actual_state == BugStatus.wont_fix)
print('Identity:',
      actual_state is desired_state,
      actual_state is BugStatus.wont_fix)
print('Ordered by value:')
try:
    print('\n'.join('  ' + s.name for s in sorted(BugStatus)))
except TypeError as err:
    print('  Cannot sort: {}'.format(err))
```

### 单一枚举值
在枚举中, 如果两个枚举对象值相同, 则认为是同一个枚举对象
```python
import enum


class BugStatus(enum.Enum):

    new = 7
    incomplete = 6
    invalid = 5
    wont_fix = 4
    in_progress = 3
    fix_committed = 2
    fix_released = 1

    by_design = 4
    closed = 1


for status in BugStatus:
    print('{:15} = {}'.format(status.name, status.value))

print('\nSame: by_design is wont_fix: ',
      BugStatus.by_design is BugStatus.wont_fix)
print('Same: closed is fix_released: ',
      BugStatus.closed is BugStatus.fix_released)
```

如果要确保枚举对象不能有重复的值, 可使用`@enum.unique`装饰器

### 程序创建
除了以继承的方式创建枚举类型, 还可以通过构造函数来创建
```python
import enum


BugStatus = enum.Enum(
    value='BugStatus',
    names=('fix_released fix_committed in_progress '
           'wont_fix invalid incomplete new'),
)

print('Member: {}'.format(BugStatus.new))

print('\nAll members:')
for status in BugStatus:
    print('{:15} = {}'.format(status.name, status.value))
```

```python
import enum


BugStatus = enum.Enum(
    value='BugStatus',
    names=[
        ('new', 7),
        ('incomplete', 6),
        ('invalid', 5),
        ('wont_fix', 4),
        ('in_progress', 3),
        ('fix_committed', 2),
        ('fix_released', 1),
    ],
)

print('All members:')
for status in BugStatus:
    print('{:15} = {}'.format(status.name, status.value))
```

### 非integer类型的值
python中enum不仅支持数字类型的枚举值, 还支持任意类型的枚举值

## collections

### ChainMap - 多个dict搜索
ChainMap用于将多个dict对象组合起来. 
```python
import collections

a = {'a': 'A', 'c': 'C'}
b = {'b': 'B', 'c': 'D'}

m = collections.ChainMap(a, b)

print('Individual Values')
print('a = {}'.format(m['a']))
print('b = {}'.format(m['b']))
print('c = {}'.format(m['c']))
print()

print('Keys = {}'.format(list(m.keys())))
print('Values = {}'.format(list(m.values())))
print()

print('Items:')
for k, v in m.items():
    print('{} = {}'.format(k, v))
print()

print('"d" in m: {}'.format(('d' in m)))

## 输出
Individual Values
a = A
b = B
c = C

Keys = ['c', 'b', 'a']
Values = ['C', 'B', 'A']

Items:
c = C
b = B
a = A

"d" in m: False
```

ChainMap使用`maps`属性保存每个dict的list对象, 由于list是可变对象, 因此其支持添加新的dict到list对象或进行排序
```python
import collections

a = {'a': 'A', 'c': 'C'}
b = {'b': 'B', 'c': 'D'}

m = collections.ChainMap(a, b)

print(m.maps)
print('c = {}\n'.format(m['c']))

# reverse the list
m.maps = list(reversed(m.maps))

print(m.maps)
print('c = {}'.format(m['c']))

## 输出
[{'a': 'A', 'c': 'C'}, {'b': 'B', 'c': 'D'}]
c = C

[{'b': 'B', 'c': 'D'}, {'a': 'A', 'c': 'C'}]
c = D
```

ChainMap也可进行数据更新
```python
import collections

a = {'a': 'A', 'c': 'C'}
b = {'b': 'B', 'c': 'D'}

m = collections.ChainMap(a, b)
print('Before: {}'.format(m['c']))
a['c'] = 'E'
print('After : {}'.format(m['c']))

Before: C
After : E
```

ChainMap还提供了一个方便的方法`new_child()`在已有dict的list对象中插入一个空的dict. 这样可起到不破坏已有dict内容的目的. 
```python
import collections

a = {'a': 'A', 'c': 'C'}
b = {'b': 'B', 'c': 'D'}

m1 = collections.ChainMap(a, b)
m2 = m1.new_child()

# 等价于
# m2=collections.ChainMap({},*m1.maps)

print('m1 before:', m1)
print('m2 before:', m2)

m2['c'] = 'E'

print('m1 after:', m1)
print('m2 after:', m2)

## 输出
m1 before: ChainMap({'a': 'A', 'c': 'C'}, {'b': 'B', 'c': 'D'})
m2 before: ChainMap({}, {'a': 'A', 'c': 'C'}, {'b': 'B', 'c': 'D'})
m1 after: ChainMap({'a': 'A', 'c': 'C'}, {'b': 'B', 'c': 'D'})
m2 after: ChainMap({'c': 'E'}, {'a': 'A', 'c': 'C'}, {'b': 'B', 'c': 'D'})
```

### Counter - 计算hash对象
Counter可用于计算相同值的个数. 类似于其他算法或语言中的bag或multiset数据结构. Counter直接继承自dict 

#### 初始化
Counter接受三种方式的初始化
- 通过元素序列(list,set)
- 通过dict
- 使用kv参数

```python
import collections

print(collections.Counter(['a', 'b', 'c', 'a', 'b', 'b']))
print(collections.Counter({'a': 2, 'b': 3, 'c': 1}))
print(collections.Counter(a=2, b=3, c=1))

## 输出
Counter({'b': 3, 'a': 2, 'c': 1})
Counter({'b': 3, 'a': 2, 'c': 1})
Counter({'b': 3, 'a': 2, 'c': 1})
```

也可以初始化一个空的Counter, 并使用`update()`方法.
```python
import collections

c = collections.Counter()
print('Initial :', c)

c.update('abcdaab')
print('Sequence:', c)

c.update({'a': 1, 'd': 5})
print('Dict    :', c)

## 输出
Initial : Counter()
Sequence: Counter({'a': 3, 'b': 2, 'c': 1, 'd': 1})
Dict    : Counter({'d': 6, 'a': 4, 'b': 2, 'c': 1})
```

#### 访问
直接通过Counter对象的`[]`操作符进行访问. Counter对于不存在的key不会抛出KeyError异常, 而是返回0
```python
import collections

c = collections.Counter('abcdaab')

for letter in 'abcde':
    print('{} : {}'.format(letter, c[letter]))

## 输出
a : 3
b : 2
c : 1
d : 1
e : 0
```

`elements()`方法返回Counter对象中的所有元素
```python
import collections

c = collections.Counter('extremely')
c['z'] = 0
print(c)
print(list(c.elements()))

## 输出
Counter({'e': 3, 'y': 1, 'm': 1, 't': 1, 'x': 1, 'l': 1, 'r': 1, 'z': 0})
['y', 'm', 'e', 'e', 'e', 't', 'x', 'l', 'r']
```

`most_common()`方法返回最常使用的元素集合

#### 算术运算
Counter对象实现了操作符重载
```python
import collections

c1 = collections.Counter(['a', 'b', 'c', 'a', 'b', 'b'])
c2 = collections.Counter('alphabet')

print('C1:', c1)
print('C2:', c2)

print('\nCombined counts:')
print(c1 + c2)

print('\nSubtraction:')
print(c1 - c2)

print('\nIntersection (taking positive minimums):')
print(c1 & c2)

print('\nUnion (taking maximums):')
print(c1 | c2)

## 输出
C1: Counter({'b': 3, 'a': 2, 'c': 1})
C2: Counter({'a': 2, 'h': 1, 'l': 1, 't': 1, 'p': 1, 'b': 1, 'e': 1})

Combined counts:
Counter({'b': 4, 'a': 4, 'h': 1, 'l': 1, 'e': 1, 'p': 1, 'c': 1, 't': 1})

Subtraction:
Counter({'b': 2, 'c': 1})

Intersection (taking positive minimums):
Counter({'a': 2, 'b': 1})

Union (taking maximums):
Counter({'b': 3, 'a': 2, 'h': 1, 'l': 1, 'e': 1, 'p': 1, 'c': 1, 't': 1})
```

### defaultdict - 当key不存在时返回默认值
标准库中提供了`setdefault()`方法来返回一个当key不存在时的默认值.而defaultdict可以让调用者在初始化时直接指定默认值生成方法
```python
import collections


def default_factory():
    return 'default value'

d = collections.defaultdict(default_factory, foo='bar')
print('d:', d)
print('foo =>', d['foo'])
print('bar =>', d['bar'])

## 输出
d: defaultdict(<function default_factory at 0x0000000000D8A950>, {'foo': 'bar'})
foo => bar
bar => default value
``` 

### Deque - 双向队列
deque支持从双向添加或删除元素. 
```python
import collections

d = collections.deque('abcdefg')
print('Deque:', d)
print('Length:', len(d))
print('Left end:', d[0])
print('Right end:', d[-1])

d.remove('c')
print('remove(c):', d)
```

#### 生产元素
```python
import collections

# Add to the right
d1 = collections.deque()
d1.extend('abcdefg')
print('extend    :', d1)
d1.append('h')
print('append    :', d1)

# Add to the left
d2 = collections.deque()
d2.extendleft(range(6))
print('extendleft:', d2)
d2.appendleft(6)
print('appendleft:', d2)

## 输出
extend    : deque(['a', 'b', 'c', 'd', 'e', 'f', 'g'])
append    : deque(['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
extendleft: deque([5, 4, 3, 2, 1, 0])
appendleft: deque([6, 5, 4, 3, 2, 1, 0])
```

#### 消费元素
```python
import collections

print('From the right:')
d = collections.deque('abcdefg')
while True:
    try:
        print(d.pop(), end='')
    except IndexError:
        break
print

print('\nFrom the left:')
d = collections.deque(range(6))
while True:
    try:
        print(d.popleft(), end='')
    except IndexError:
        break
print

## 输出
From the right:
gfedcba
From the left:
012345
```

deque是线程安全的, 因此可以在不同线程中同步操作
```python
import collections
import threading
import time

candle = collections.deque(range(5))


def burn(direction, nextSource):
    while True:
        try:
            next = nextSource()
        except IndexError:
            break
        else:
            print('{:>8}: {}'.format(direction, next))
            time.sleep(0.1)
    print('{:>8} done'.format(direction))
    return

left = threading.Thread(target=burn,
                        args=('Left', candle.popleft))
right = threading.Thread(target=burn,
                         args=('Right', candle.pop))

left.start()
right.start()

## 输出
    Left: 0
   Right: 4
   Right: 3
    Left: 1
   Right: 2
    Left done
   Right done
```

#### 轮转
deque另一个常用的方法是`rotate()`, 其可以将其中的元素轮转
```python
import collections

d = collections.deque(range(10))
print('Normal        :', d)

d = collections.deque(range(10))
d.rotate(2)
print('Right rotation:', d)

d = collections.deque(range(10))
d.rotate(-2)
print('Left rotation :', d)

## 输出
Normal        : deque([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
Right rotation: deque([8, 9, 0, 1, 2, 3, 4, 5, 6, 7])
Left rotation : deque([2, 3, 4, 5, 6, 7, 8, 9, 0, 1])
```

#### 限制队列长度
deque可配置队列的最大长度. 当超过队列最大长度时, 现有元素就会被丢弃. 
```python
import collections
import random

# Set the random seed so we see the same output each time
# the script is run.
random.seed(1)

d1 = collections.deque(maxlen=3)
d2 = collections.deque(maxlen=3)

for i in range(5):
    n = random.randint(0, 100)
    print('n =', n)
    d1.append(n)
    d2.appendleft(n)
    print('D1:', d1)
    print('D2:', d2)

# 输出
n = 17
D1: deque([17], maxlen=3)
D2: deque([17], maxlen=3)
n = 72
D1: deque([17, 72], maxlen=3)
D2: deque([72, 17], maxlen=3)
n = 97
D1: deque([17, 72, 97], maxlen=3)
D2: deque([97, 72, 17], maxlen=3)
n = 8
D1: deque([72, 97, 8], maxlen=3)
D2: deque([8, 97, 72], maxlen=3)
n = 32
D1: deque([97, 8, 32], maxlen=3)
D2: deque([32, 8, 97], maxlen=3)
```

### namedtuple - 让tuple子类具有名称字段
我们对于tuple元素的访问一般通过下标来使用. 有时候, 这并不方便. 这时候, 就需要考虑namedtuple对象了.

#### 定义
namedtuple是一个工厂函数
```python
import collections

Person = collections.namedtuple('Person', 'name age')

bob = Person(name='Bob', age=30)
print('\nRepresentation:', bob)

jane = Person(name='Jane', age=29)
print('\nField by name:', jane.name)

print('\nFields by index:')
for p in [bob, jane]:
    print('{} is {} years old'.format(*p))

## 输出
Representation: Person(name='Bob', age=30)

Field by name: Jane

Fields by index:
Bob is 30 years old
Jane is 29 years old
```

和tuple一样, namedtuple也是不可变对象, 下面代码要修改pat的age会抛出AttributeError异常
```python
import collections

Person = collections.namedtuple('Person', 'name age')

pat = Person(name='Pat', age=12)
print('\nRepresentation:', pat)

pat.age = 21
```

#### 无效的字段名称
namedtuple中字段名称不能和python关键词相同, 也不能重复. 
```python
import collections

try:
    collections.namedtuple('Person', 'name class age')
except ValueError as err:
    print(err)

try:
    collections.namedtuple('Person', 'name age age')
except ValueError as err:
    print(err)

# 输出
Type names and field names cannot be a keyword: 'class'
Encountered duplicate field name: 'age'
```

namedtuple提供了一个bool型的参数`rename`, 当设置为True时, 针对上述无效的字段名称会自动进行重命名,而不是抛出异常. 
```python
import collections

with_class = collections.namedtuple(
    'Person', 'name class age',
    rename=True)
print(with_class._fields)

two_ages = collections.namedtuple(
    'Person', 'name age age',
    rename=True)
print(two_ages._fields)
```

#### 特殊属性
namedtuple内部有一些以下划线(_)开头的属性或方法, 具有些特殊的用途. 
- `_fields`: 保存字段名称
- `_asdict()`: 将namedtuple转换成OrderedDict
- `_replace()`: 替换字段的值

### OrderedDict - 记住添加到dict的元素顺序
```python
import collections

print('Regular dictionary:')
d = {}
d['a'] = 'A'
d['b'] = 'B'
d['c'] = 'C'

for k, v in d.items():
    print(k, v)

print('\nOrderedDict:')
d = collections.OrderedDict()
d['a'] = 'A'
d['b'] = 'B'
d['c'] = 'C'

for k, v in d.items():
    print(k, v)

## 输出
Regular dictionary:
b B
c C
a A

OrderedDict:
a A
b B
c C
```

### 等价性
dict依据其元素及排序来确认两个dict的等价性, OrderedDict同样如此. 
```python
import collections

print('dict       :',)
d1 = {}
d1['a'] = 'A'
d1['b'] = 'B'
d1['c'] = 'C'

d2 = {}
d2['c'] = 'C'
d2['b'] = 'B'
d2['a'] = 'A'

print(d1 == d2)

print('OrderedDict:',)

d1 = collections.OrderedDict()
d1['a'] = 'A'
d1['b'] = 'B'
d1['c'] = 'C'

d2 = collections.OrderedDict()
d2['c'] = 'C'
d2['b'] = 'B'
d2['a'] = 'A'

print(d1 == d2)		# 顺序不同, 因此不相等

## 输出
dict       :
True
OrderedDict:
False
```

#### 重排序
OrderedDict提供了`move_to_end()`方法, 可用于移动元素位置
```python
import collections

d = collections.OrderedDict(
    [('a', 'A'), ('b', 'B'), ('c', 'C')]
)

print('Before:')
for k, v in d.items():
    print(k, v)

d.move_to_end('b')

print('\nmove_to_end():')
for k, v in d.items():
    print(k, v)

d.move_to_end('b', last=False)

print('\nmove_to_end(last=False):')
for k, v in d.items():
    print(k, v)

# 输出
Before:
a A
b B
c C

move_to_end():
a A
c C
b B

move_to_end(last=False):
b B
a A
c C
```

### collections.abc - 容器的抽象基础类
![abstract-base-classes](attachment/img/2/abstract-base-classes.png) 

### array - 固定类型数据的序列
array类似于list, 除了其元素类型必须是相同的基本类型. 
![typecode-for-array-members](attachment/img/2/typecode-for-array-members.png) 

#### 初始化
```python
import array
import binascii

s = b'This is the array.'
a = array.array('b', s)

print('As byte string:', s)
print('As array      :', a)
print('As hex        :', binascii.hexlify(a))

# 输出
As byte string: b'This is the array.'
As array      : array('b', [84, 104, 105, 115, 32, 105, 115, 32, 116, 104, 101, 32, 97, 114, 114, 97, 121, 46])
As hex        : b'54686973206973207468652061727261792e'
```

#### 操作
```python
import array
import pprint

a = array.array('i', range(3))
print('Initial :', a)

a.extend(range(3))
print('Extended:', a)

print('Slice   :', a[2:5])

print('Iterator:')
print(list(enumerate(a)))

# 输出
Initial : array('i', [0, 1, 2])
Extended: array('i', [0, 1, 2, 0, 1, 2])
Slice   : array('i', [2, 0, 1])
Iterator:
[(0, 0), (1, 1), (2, 2), (3, 0), (4, 1), (5, 2)]
```

array提供了`tobytes()`和`frombytes()`方法用于byte和str(注意, 不是unicode str)之间的转换
```python
import array
import binascii

a = array.array('i', range(5))
print('A1:', a)

as_bytes = a.tobytes()
print('Bytes:', binascii.hexlify(as_bytes))

a2 = array.array('i')
a2.frombytes(as_bytes)
print('A2:', a2)

# 输出
A1: array('i', [0, 1, 2, 3, 4])
Bytes: b'0000000001000000020000000300000004000000'
A2: array('i', [0, 1, 2, 3, 4])
```

### heapq - 堆排序算法
heap是一个类似于树状的数据结构,每个直接的都有个排序好的父节点. 

max-heap保证父节点比其任何子节点大, min-heap则要求父节点比其任何子节点小. heapq实现了min-heap

#### 创建
heapq有两种方式创建:
- `heapq.heappush` 
	```python
	import heapq
	from heapq_showtree import show_tree
	from heapq_heapdata import data
	
	heap = []
	print('random :', data)
	print()
	
	for n in data:
	    print('add {:>3}:'.format(n))
	    heapq.heappush(heap, n)
	    show_tree(heap)
	```

- `heapq.heapify`
	```python
	import heapq
	from heapq_showtree import show_tree
	from heapq_heapdata import data
	
	print('random    :', data)
	heapq.heapify(data)
	print('heapified :')
	show_tree(data)
	```

#### 访问元素
`heappop()`方法用于删除最小的元素值
```python
import heapq
from heapq_showtree import show_tree
from heapq_heapdata import data

print('random    :', data)
heapq.heapify(data)
print('heapified :')
show_tree(data)
print

for i in range(2):
    smallest = heapq.heappop(data)
    print('pop    {:>3}:'.format(smallest))
    show_tree(data)

# 输出
random    : [19, 9, 4, 10, 11]
heapified :

                 4                  
        9                 19        
    10       11   
------------------------------------

pop      4:

                 9                  
        10                19        
    11   
------------------------------------

pop      9:

                 10                 
        11                19        
------------------------------------
```

` heapreplace()`方法用于替换最小的元素值
```python
import heapq
from heapq_showtree import show_tree
from heapq_heapdata import data

heapq.heapify(data)
print('start:')
show_tree(data)

for n in [0, 13]:
    smallest = heapq.heapreplace(data, n)
    print('replace {:>2} with {:>2}:'.format(smallest, n))
    show_tree(data)

# 输出
random    : [19, 9, 4, 10, 11]
heapified :

                 4                  
        9                 19        
    10       11   
------------------------------------

pop      4:

                 9                  
        10                19        
    11   
------------------------------------

pop      9:

                 10                 
        11                19        
------------------------------------
```

nlargest() 和 nsmallest()可用于检索heapq中最大或最小的n个元素
```python
import heapq
from heapq_heapdata import data

print('all       :', data)
print('3 largest :', heapq.nlargest(3, data))
print('from sort :', list(reversed(sorted(data)[-3:])))
print('3 smallest:', heapq.nsmallest(3, data))
print('from sort :', sorted(data)[:3])

# 输出
all       : [19, 9, 4, 10, 11]
3 largest : [19, 11, 10]
from sort : [19, 11, 10]
3 smallest: [4, 9, 10]
from sort : [4, 9, 10]
```

### bisect - 保持list的排序顺序
bisect模块可在元素添加进list后保持list的排序顺序

```python
import bisect

# A series of random numbers
values = [14, 85, 77, 26, 50, 45, 66, 79, 10, 3, 84, 77, 1]

print('New  Pos  Contents')
print('---  ---  --------')

l = []
for i in values:
    position = bisect.bisect(l, i)
    bisect.insort(l, i)
    print('{:3}  {:3}'.format(i, position), l)

# 输出
New  Pos  Contents
---  ---  --------
 14    0 [14]
 85    1 [14, 85]
 77    1 [14, 77, 85]
 26    1 [14, 26, 77, 85]
 50    2 [14, 26, 50, 77, 85]
 45    2 [14, 26, 45, 50, 77, 85]
 66    4 [14, 26, 45, 50, 66, 77, 85]
 79    6 [14, 26, 45, 50, 66, 77, 79, 85]
 10    0 [10, 14, 26, 45, 50, 66, 77, 79, 85]
  3    0 [3, 10, 14, 26, 45, 50, 66, 77, 79, 85]
 84    9 [3, 10, 14, 26, 45, 50, 66, 77, 79, 84, 85]
 77    8 [3, 10, 14, 26, 45, 50, 66, 77, 77, 79, 84, 85]
  1    0 [1, 3, 10, 14, 26, 45, 50, 66, 77, 77, 79, 84, 85]
```

`bisect_left()`,`insort_left()`用于处理当元素相同时,新元素插入在list中相同元素的左边; `bisect_right()`,`insort_right()`用于处理当元素相同时,新元素插入在list中相同元素的右边; 

### queue - 线程安全的FIFO实现

#### FIFO
```python
import queue

q = queue.Queue()

for i in range(5):
    q.put(i)

while not q.empty():
    print(q.get(), end=' ')
print()

# 输出
0 1 2 3 4
``` 
#### LIFO
```python
import queue

q = queue.LifoQueue()

for i in range(5):
    q.put(i)

while not q.empty():
    print(q.get(), end=' ')
print()

# 输出
4 3 2 1 0 
```

#### Priority
```python
import functools
import queue
import threading


@functools.total_ordering
class Job:

    def __init__(self, priority, description):
        self.priority = priority
        self.description = description
        print('New job:', description)
        return

    def __eq__(self, other):
        try:
            return self.priority == other.priority
        except AttributeError:
            return NotImplemented

    def __lt__(self, other):
        try:
            return self.priority < other.priority
        except AttributeError:
            return NotImplemented


q = queue.PriorityQueue()

q.put(Job(3, 'Mid-level job'))
q.put(Job(10, 'Low-level job'))
q.put(Job(1, 'Important job'))


def process_job(q):
    while True:
        next_job = q.get()
        print('Processing job:', next_job.description)
        q.task_done()

workers = [
    threading.Thread(target=process_job, args=(q,)),
    threading.Thread(target=process_job, args=(q,)),
]
for w in workers:
    w.setDaemon(True)
    w.start()

q.join()

# 输出
New job: Mid-level job
New job: Low-level job
New job: Important job
Processing job: Important job
Processing job: Mid-level job
Processing job: Low-level job
```

### struct - 二进制数据结构
struct模块类似于正则表达式, 可通过一些规则将对象转换为字符串或反之. 

```python
import struct
import binascii

values = (1, 'ab'.encode('utf-8'), 2.7)
s = struct.Struct('I 2s f')
packed_data = s.pack(*values)

print('Original values:', values)
print('Format string  :', s.format)
print('Uses           :', s.size, 'bytes')
print('Packed Value   :', binascii.hexlify(packed_data))

# 输出
Original values: (1, b'ab', 2.7)
Format string  : b'I 2s f'
Uses           : 12 bytes
Packed Value   : b'0100000061620000cdcc2c40'
```

```python
import struct
import binascii

packed_data = binascii.unhexlify(b'0100000061620000cdcc2c40')

s = struct.Struct('I 2s f')
unpacked_data = s.unpack(packed_data)
print('Unpacked Values:', unpacked_data)

# 输出
Unpacked Values: (1, b'ab', 2.700000047683716)
```

#### 字节顺序
默认情况下, struct模块使用C库的字节顺序, 但这可以通过标识符修改.

![struct-byte-order](attachment/img/2/struct-byte-order.png) 

#### 缓存
struct模块支持直接将pack后的字符输出到缓存中(`pack_into()`),或从缓存中读入(`pack_from()`).


### weakref - 对象的非永久引用
weakref支持对对象的弱引用. 通常的引用会添加对对象的引用计数, 确保在垃圾回收时不会被回收. 但是如果一个对象只剩下一个弱引用，那么它可能被垃圾收集器收回

#### 引用
```python
import weakref


class ExpensiveObject:

    def __del__(self):
        print('(Deleting {})'.format(self))


obj = ExpensiveObject()
r = weakref.ref(obj)

print('obj:', obj)
print('ref:', r)
print('r():', r())

print('deleting obj')
del obj
print('r():', r())

# 输出
obj: <__main__.ExpensiveObject object at 0x0000000000DAF7F0>
ref: <weakref at 0x0000000000A21F48; to 'ExpensiveObject' at 0x0000000000DAF7F0>
r(): <__main__.ExpensiveObject object at 0x0000000000DAF7F0>
deleting obj
(Deleting <__main__.ExpensiveObject object at 0x0000000000DAF7F0>)
r(): None
```

#### 引用回调
ref构造函数支持一个可选的钩子函数, 在对象被删除时使用.
```python
import weakref


class ExpensiveObject:

    def __del__(self):
        print('(Deleting {})'.format(self))


def callback(reference):
    """Invoked when referenced object is deleted"""
    print('callback({!r})'.format(reference))


obj = ExpensiveObject()
r = weakref.ref(obj, callback)

print('obj:', obj)
print('ref:', r)
print('r():', r())

print('deleting obj')
del obj
print('r():', r())

# 输出
obj: <__main__.ExpensiveObject object at 0x0000000000D5B860>
ref: <weakref at 0x0000000000D61F48; to 'ExpensiveObject' at 0x0000000000D5B860>
r(): <__main__.ExpensiveObject object at 0x0000000000D5B860>
deleting obj
(Deleting <__main__.ExpensiveObject object at 0x0000000000D5B860>)
callback(<weakref at 0x0000000000D61F48; dead>)
r(): None
```

也可以使用`finalize `对象
```python
import weakref


class ExpensiveObject:

    def __del__(self):
        print('(Deleting {})'.format(self))


def on_finalize(*args):
    print('on_finalize({!r})'.format(args))


obj = ExpensiveObject()
weakref.finalize(obj, on_finalize, 'extra argument')

del obj
```

finalize对象还有个`atexit`属性可作为程序结束的状态码

如果对finalize实例化出来的对象进行引用, 并设置`atexit`为False, 会导致引用对象永远不会被gc
```python
import gc
import weakref


class ExpensiveObject:

    def __del__(self):
        print('(Deleting {})'.format(self))


def on_finalize(*args):
    print('on_finalize({!r})'.format(args))


obj = ExpensiveObject()
obj_id = id(obj)

f = weakref.finalize(obj, on_finalize, obj)
f.atexit = False

del obj

for o in gc.get_objects():
    if id(o) == obj_id:
        print('found uncollected object in gc')

# 输出
found uncollected object in gc
```

#### 代理
有时候, 使用代理会比使用弱引用更有效. 代理可以作为元素对象使用.
```python
import weakref


class ExpensiveObject:

    def __init__(self, name):
        self.name = name

    def __del__(self):
        print('(Deleting {})'.format(self))


obj = ExpensiveObject('My Object')
r = weakref.ref(obj)
p = weakref.proxy(obj)

print('via obj:', obj.name)
print('via ref:', r().name)
print('via proxy:', p.name)
del obj
print('via proxy:', p.name)

via obj: My Object
via ref: My Object
via proxy: My Object
(Deleting <__main__.ExpensiveObject object at 0x0000000000D6B550>)
Traceback (most recent call last):
  File "L:/github/pymotw/pymotw-3/source/weakref/weakref_proxy.py", line 30, in <module>
    print('via proxy:', p.name)
ReferenceError: weakly-referenced object no longer exists
```

### copy - 对象复制

#### 浅拷贝
`copy.copy()`提供了对象的浅拷贝功能
```python
import copy
import functools


@functools.total_ordering
class MyClass:

    def __init__(self, name):
        self.name = name

    def __eq__(self, other):
        return self.name == other.name

    def __gt__(self, other):
        return self.name > other.name


a = MyClass('a')
my_list = [a]
dup = copy.copy(my_list)

print('             my_list:', my_list)
print('                 dup:', dup)
print('      dup is my_list:', (dup is my_list))
print('      dup == my_list:', (dup == my_list))
print('dup[0] is my_list[0]:', (dup[0] is my_list[0]))
print('dup[0] == my_list[0]:', (dup[0] == my_list[0]))

# 输出
             my_list: [<__main__.MyClass object at 0x0000000000D4BC50>]
                 dup: [<__main__.MyClass object at 0x0000000000D4BC50>]
      dup is my_list: False
      dup == my_list: True
dup[0] is my_list[0]: True
dup[0] == my_list[0]: True
```

#### 深拷贝
`copy.deepcopy()`提供了对象的浅拷贝功能
```python
import copy
import functools


@functools.total_ordering
class MyClass:

    def __init__(self, name):
        self.name = name

    def __eq__(self, other):
        return self.name == other.name

    def __gt__(self, other):
        return self.name > other.name


a = MyClass('a')
my_list = [a]
dup = copy.deepcopy(my_list)

print('             my_list:', my_list)
print('                 dup:', dup)
print('      dup is my_list:', (dup is my_list))
print('      dup == my_list:', (dup == my_list))
print('dup[0] is my_list[0]:', (dup[0] is my_list[0]))
print('dup[0] == my_list[0]:', (dup[0] == my_list[0]))

# 输出
             my_list: [<__main__.MyClass object at 0x000000000068BC50>]
                 dup: [<__main__.MyClass object at 0x00000000006FF860>]
      dup is my_list: False
      dup == my_list: True
dup[0] is my_list[0]: False
dup[0] == my_list[0]: True
```

#### 自定义拷贝行为
python提供了两个对象方法, 用于自定义拷贝的行为:
- `__copy()__`: 不带参数, 返回浅拷贝对象
- `__deepcopy()__`: 带一个memo dict参数,返回深拷贝对象. 

```python
import copy
import functools


@functools.total_ordering
class MyClass:

    def __init__(self, name):
        self.name = name

    def __eq__(self, other):
        return self.name == other.name

    def __gt__(self, other):
        return self.name > other.name

    def __copy__(self):
        print('__copy__()')
        return MyClass(self.name)

    def __deepcopy__(self, memo):
        print('__deepcopy__({})'.format(memo))
        return MyClass(copy.deepcopy(self.name, memo))


a = MyClass('a')

sc = copy.copy(a)
dc = copy.deepcopy(a)

# 输出
__copy__()
__deepcopy__({})
```

### pprint - 漂亮的打印数据结构
```python
from pprint import pprint

from pprint_data import data

print('PRINT:')
print(data)
print()
print('PPRINT:')
pprint(data)

# 输出
PRINT:
[(1, {'d': 'D', 'a': 'A', 'b': 'B', 'c': 'C'}), (2, {'l': 'L', 'g': 'G', 'j': 'J', 'h': 'H', 'f': 'F', 'i': 'I', 'k': 'K', 'e': 'E'})]

PPRINT:
[(1, {'a': 'A', 'b': 'B', 'c': 'C', 'd': 'D'}),
 (2,
  {'e': 'E',
   'f': 'F',
   'g': 'G',
   'h': 'H',
   'i': 'I',
   'j': 'J',
   'k': 'K',
   'l': 'L'})]
```

对应任何类, 只要实现了`__repr()__`方法, pprint也能按此格式打印
```python
from pprint import pprint


class node:

    def __init__(self, name, contents=[]):
        self.name = name
        self.contents = contents[:]

    def __repr__(self):
        return (
            'node(' + repr(self.name) + ', ' +
            repr(self.contents) + ')'
        )


trees = [
    node('node-1'),
    node('node-2', [node('node-2-1')]),
    node('node-3', [node('node-3-1')]),
]
pprint(trees)

# 输出
[node('node-1', []),
 node('node-2', [node('node-2-1', [])]),
 node('node-3', [node('node-3-1', [])])]
```

pprint可通过depth这个kv参数限制打印的层级; 通过width这个kv参数控制列宽