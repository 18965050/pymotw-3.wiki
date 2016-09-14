## 算法

### functools - 函数操作工具
functools模块的主要类是`partial`,它可以使用默认参数包装一个callable对象. 
```python
import functools


def myfunc(a, b=2):
    "Docstring for myfunc()."
    print('  called myfunc with:', (a, b))


def show_details(name, f, is_partial=False):
    "Show details of a callable object."
    print('{}:'.format(name))
    print('  object:', f)
    if not is_partial:
        print('  __name__:', f.__name__)
    if is_partial:
        print('  func:', f.func)
        print('  args:', f.args)
        print('  keywords:', f.keywords)
    return


show_details('myfunc', myfunc)
myfunc('a', 3)
print()

# Set a different default value for 'b', but require
# the caller to provide 'a'.
p1 = functools.partial(myfunc, b=4)
show_details('partial with named default', p1, True)
p1('passing a')
p1('override b', b=5)
print()

# Set default values for both 'a' and 'b'.
p2 = functools.partial(myfunc, 'default a', b=99)
show_details('partial with defaults', p2, True)
p2()
p2(b='override b')
print()

# 输出
  object: <function myfunc at 0x0000000000647F28>
  __name__: myfunc
  called myfunc with: ('a', 3)

partial with named default:
  object: functools.partial(<function myfunc at 0x0000000000647F28>, b=4)
  func: <function myfunc at 0x0000000000647F28>
  args: ()
  keywords: {'b': 4}
  called myfunc with: ('passing a', 4)
  called myfunc with: ('override b', 5)

partial with defaults:
  object: functools.partial(<function myfunc at 0x0000000000647F28>, 'default a', b=99)
  func: <function myfunc at 0x0000000000647F28>
  args: ('default a',)
  keywords: {'b': 99}
  called myfunc with: ('default a', 99)
  called myfunc with: ('default a', 'override b')
```

`partial`对象默认没有`__name__`或`__doc__`属性,这可以使用`update_wrapper()`方法来从原始函数中拷贝过来

```python
def myfunc(a, b=2):
    "Docstring for myfunc()."
    print('  called myfunc with:', (a, b))

p1 = functools.partial(myfunc, b=4)
functools.update_wrapper(p1, myfunc)
```

`partial`不仅仅用于函数, 还可以用在callable对象上. 
`partialmethod()`用于和不和对象绑定的方法上,并返回一个callable对象.
```python
import functools


def standalone(self, a=1, b=2):
    "Standalone function"
    print('  called standalone with:', (self, a, b))
    if self is not None:
        print('  self.attr =', self.attr)


class MyClass:
    "Demonstration class for functools"

    def __init__(self):
        self.attr = 'instance attribute'

    method1 = functools.partialmethod(standalone)
    method2 = functools.partial(standalone)


o = MyClass()

print('standalone')
standalone(None)
print()

print('method1 as partialmethod')
o.method1()
print()

print('method2 as partial')
try:
    o.method2()
except TypeError as err:
    print('ERROR: {}'.format(err))
```

#### 获取装饰器的函数属性
这个应该比较熟悉, 即`@functools.wrap`, 其内部使用上面说明的`update_wrapper()`

#### 比较
在python2.0中. 类提供了`__cmp__()`方法,并返回-1,0或1来表示小于, 等于和大于. 到了python2.1的版本中, 类提供了更加丰富的比较函数,比如`__lt__()`,`__le__()`,`__eq__()`,`__ne__()`,`__gt__()`,`__ge__()`等等. 
不过, 到了python3.0的版本后, `__cmp__()`方法被废除掉了, 而是使用functools模块提供的工具了

- 丰富的比较: functools.total_ordering是一个用在类上的装饰器, 可通过重载比较方法来进行比较
	```python
	import functools
	import inspect
	from pprint import pprint
	
	
	@functools.total_ordering
	class MyObject:
	
	    def __init__(self, val):
	        self.val = val
	
	    def __eq__(self, other):
	        print('  testing __eq__({}, {})'.format(
	            self.val, other.val))
	        return self.val == other.val
	
	    def __gt__(self, other):
	        print('  testing __gt__({}, {})'.format(
	            self.val, other.val))
	        return self.val > other.val
	
	
	print('Methods:\n')
	pprint(inspect.getmembers(MyObject, inspect.isfunction))
	
	a = MyObject(1)
	b = MyObject(2)
	
	print('\nComparisons:')
	for expr in ['a < b', 'a <= b', 'a == b', 'a >= b', 'a > b']:
	    print('\n{:<6}:'.format(expr))
	    result = eval(expr)
	    print('  result of {}: {}'.format(expr, result))

	# 输出
	Methods:
	
	[('__eq__', <function MyObject.__eq__ at 0x000000000347C950>),
	 ('__ge__', <function _ge_from_gt at 0x0000000000DCB620>),
	 ('__gt__', <function MyObject.__gt__ at 0x000000000347C9D8>),
	 ('__init__', <function MyObject.__init__ at 0x000000000347C8C8>),
	 ('__le__', <function _le_from_gt at 0x0000000000DCB6A8>),
	 ('__lt__', <function _lt_from_gt at 0x0000000000DCB598>)]
	
	Comparisons:
	
	a < b :
	  testing __gt__(1, 2)
	  testing __eq__(1, 2)
	  result of a < b: True
	
	a <= b:
	  testing __gt__(1, 2)
	  result of a <= b: True
	
	a == b:
	  testing __eq__(1, 2)
	  result of a == b: False
	
	a >= b:
	  testing __gt__(1, 2)
	  testing __eq__(1, 2)
	  result of a >= b: False
	
	a > b :
	  testing __gt__(1, 2)
	  result of a > b: False	
	```

#### caching
`lru_cache()`提供了一个LRU(最近最少使用)的缓存策略. 
```python
import functools


@functools.lru_cache()
def expensive(a, b):
    print('expensive({}, {})'.format(a, b))
    return a * b


MAX = 2

print('First set of calls:')
for i in range(MAX):
    for j in range(MAX):
        expensive(i, j)
print(expensive.cache_info())

print('\nSecond set of calls:')
for i in range(MAX + 1):
    for j in range(MAX + 1):
        expensive(i, j)
print(expensive.cache_info())

print('\nClearing cache:')
expensive.cache_clear()
print(expensive.cache_info())

print('\nThird set of calls:')
for i in range(MAX):
    for j in range(MAX):
        expensive(i, j)
print(expensive.cache_info())

# 输出
First set of calls:
expensive(0, 0)
expensive(0, 1)
expensive(1, 0)
expensive(1, 1)
CacheInfo(hits=0, misses=4, maxsize=128, currsize=4)

Second set of calls:
expensive(0, 2)
expensive(1, 2)
expensive(2, 0)
expensive(2, 1)
expensive(2, 2)
CacheInfo(hits=4, misses=9, maxsize=128, currsize=9)

Clearing cache:
CacheInfo(hits=0, misses=0, maxsize=128, currsize=0)

Third set of calls:
expensive(0, 0)
expensive(0, 1)
expensive(1, 0)
expensive(1, 1)
CacheInfo(hits=0, misses=4, maxsize=128, currsize=4)
```

`lru_cache`装饰器还有一个maxsize kv参数.用于设定缓存的最大容量

#### reduce
`reduce()`方法用于进行数据集的reduce操作
```python
import functools


def do_reduce(a, b):
    print('do_reduce({}, {})'.format(a, b))
    return a + b


data = range(1, 5)
print(data)
result = functools.reduce(do_reduce, data)
print('result: {}'.format(result))

# 输出
range(1, 5)
do_reduce(1, 2)
do_reduce(3, 3)
do_reduce(6, 4)
result: 10
```

`reduce()`方法还有个初始化参数
```python
result = functools.reduce(do_reduce, data, 99)
```

#### 执行跳转
有时候, 我们希望根据函数参数的不同或参数类型的不同执行不同的操作, 这可通过`singledispatch()`来实现
```python
import functools


@functools.singledispatch
def myfunc(arg):
    print('default myfunc({!r})'.format(arg))


@myfunc.register(int)
def myfunc_int(arg):
    print('myfunc_int({})'.format(arg))


@myfunc.register(list)
def myfunc_list(arg):
    print('myfunc_list()')
    for item in arg:
        print('  {}'.format(item))


myfunc('string argument')
myfunc(1)
myfunc(2.3)
myfunc(['a', 'b', 'c'])

# 输出
default myfunc('string argument')
myfunc_int(1)
default myfunc(2.3)
myfunc_list()
  a
  b
  c
```

使用`singledispatch`时, 如果没有精确匹配, 则寻找最接近的类型匹配
```python
import functools


class A:
    pass


class B(A):
    pass


class C(A):
    pass


class D(B):
    pass


class E(C, D):
    pass


@functools.singledispatch
def myfunc(arg):
    print('default myfunc({})'.format(arg.__class__.__name__))


@myfunc.register(A)
def myfunc_A(arg):
    print('myfunc_A({})'.format(arg.__class__.__name__))


@myfunc.register(B)
def myfunc_B(arg):
    print('myfunc_B({})'.format(arg.__class__.__name__))


@myfunc.register(C)
def myfunc_C(arg):
    print('myfunc_C({})'.format(arg.__class__.__name__))


myfunc(A())
myfunc(B())
myfunc(C())
myfunc(D())
myfunc(E())

# 输出
myfunc_A(A)
myfunc_B(B)
myfunc_C(C)
myfunc_B(D)
myfunc_C(E)
```

### itertools - 迭代器方法

#### 合并和分离迭代器
```python
from itertools import *

for i in chain([1, 2, 3], ['a', 'b', 'c']):
    print(i, end=' ')
print()

# 输出
1 2 3 a b c 
```

python内建的`zip()`函数用于组合多个iterator到同一个tuple中, 但tuple长度为最短iterator的长度. 如果要使用最长iterator的长度, 就要使用`zip_longest()`函数了.
```python
from itertools import *

r1 = range(3)
r2 = range(2)

print('zip stops early:')
print(list(zip(r1, r2)))

r1 = range(3)
r2 = range(2)

print('\nzip_longest processes all of the values:')
print(list(zip_longest(r1, r2)))

# 输出
zip stops early:
[(0, 0), (1, 1)]

zip_longest processes all of the values:
[(0, 0), (1, 1), (2, None)]
```

`islice()`函数接收一个可索引(index)输入的iterator对象, 并返回iterator对象
```python
from itertools import *

print('Stop at 5:')
for i in islice(count(), 5):
    print(i, end=' ')
print('\n')

print('Start at 5, Stop at 10:')
for i in islice(count(), 5, 10):
    print(i, end=' ')
print('\n')

print('By tens to 100:')
for i in islice(count(), 0, 100, 10):
    print(i, end=' ')
print('\n')

# 输出
Stop at 5:
0 1 2 3 4 

Start at 5, Stop at 10:
5 6 7 8 9 

By tens to 100:
0 10 20 30 40 50 60 70 80 90 
```

`tee()`函数接收一个iterator对象, 并返回多个独立的iterator对象(默认为2个). **需要注意的是, 返回的多个iterator对象共享输入的iterator对象.** 
```python
from itertools import *

r = islice(count(), 5)
i1, i2 = tee(r)

print('r:', end=' ')
for i in r:
    print(i, end=' ')
    if i > 1:
        break
print()

print('i1:', list(i1))	# 原始的iterator已经消耗了前3个元素
print('i2:', list(i2))

# 输出
r: 0 1 2 
i1: [3, 4]
i2: [3, 4]
```

#### 转换输入
python内建的`map()`函数会将iterator对象适配到某个函数中, 并返回结果
```python
def times_two(x):
    return 2 * x


def multiply(x, y):
    return (x, y, x * y)


print('Doubles:')
for i in map(times_two, range(5)):
    print(i)

print('\nMultiples:')
r1 = range(5)
r2 = range(5, 10)
for i in map(multiply, r1, r2):
    print('{:d} * {:d} = {:d}'.format(*i))

print('\nStopping:')
r1 = range(5)
r2 = range(2)
for i in map(multiply, r1, r2):
    print(i)

# 输出
Doubles:
0
2
4
6
8

Multiples:
0 * 5 = 0
1 * 6 = 6
2 * 7 = 14
3 * 8 = 24
4 * 9 = 36

Stopping:
(0, 0, 0)
(1, 1, 1)
```

itertools模块的`starmap()`函数类似于`map()`, 它创建一个迭代器,生成值func(*item),其中item来自iterable,只有当iterable生成的项适用于这种调用函数的方式时,此函数才有效
```python
from itertools import *

values = [(0, 5), (1, 6), (2, 7), (3, 8), (4, 9)]

for i in starmap(lambda x, y: (x, y, x * y), values):
    print('{} * {} = {}'.format(*i))

# 输出
0 * 5 = 0
1 * 6 = 6
2 * 7 = 14
3 * 8 = 24
4 * 9 = 36
```

#### 产生新值
` count()`函数返回一个连续Number类型的iterator对象(默认从0开始, 步长为1).此函数还可以设置开始值和步长
```python
from itertools import *

for i in zip(count(1), ['a', 'b', 'c']):
    print(i)

# 输出
(1, 'a')
(2, 'b')
(3, 'c')
```

`cycle()`函数返回一个iterator对象, 循环的遍历给定的值. 
`repeat()`函数返回一个iterator对象, 重复给定的值N遍

#### 过滤
`dropwhile()`函数返回一个iterator对象, iterator元素为从第一个不满足给定函数的判定开始.
```python
from itertools import *


def should_drop(x):
    print('Testing:', x)
    return x < 1

for i in dropwhile(should_drop, [-1, 0, 1, 2, -2]):
    print('Yielding:', i)

# 输出
Testing: -1
Testing: 0
Testing: 1
Yielding: 1
Yielding: 2
Yielding: -2
```

`takewhile()`和`dropwhile()`执行逻辑相反
```python
from itertools import *


def should_take(x):
    print('Testing:', x)
    return x < 2

for i in takewhile(should_take, [-1, 0, 1, 2, -2]):
    print('Yielding:', i)

# 输出
Testing: -1
Yielding: -1
Testing: 0
Yielding: 0
Testing: 1
Yielding: 1
Testing: 2
```

`filter()`函数返回一个iterator对象, iterator元素为所有满足判定的元素(`filter()`已从itertools模块拿出,变成内建函数了)
```python
from itertools import *


def check_item(x):
    print('Testing:', x)
    return x < 1

for i in filter(check_item, [-1, 0, 1, 2, -2]):
    print('Yielding:', i)

# 输出
Testing: -1
Yielding: -1
Testing: 0
Yielding: 0
Testing: 1
Testing: 2
Testing: -2
Yielding: -2
```

`filterfalse()`和`filter()`执行逻辑相反
```python
from itertools import *


def check_item(x):
    print('Testing:', x)
    return x < 1

for i in filterfalse(check_item, [-1, 0, 1, 2, -2]):
    print('Yielding:', i)

# 输出
Testing: -1
Testing: 0
Testing: 1
Yielding: 1
Testing: 2
Yielding: 2
Testing: -2
```

`compress()`函数也可以起到过滤的作用, 其不使用判定函数,而是使用一个bool型的selector
```python
from itertools import *

every_third = cycle([False, False, True])
data = range(1, 10)

for i in compress(data, every_third):
    print(i, end=' ')
print()

# 输出
3 6 9 
```

#### 分组
`groupby()`函数返回一个iterator对象, 元素已经被分组.
```python
import functools
from itertools import *
import operator
import pprint


@functools.total_ordering
class Point:

    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return '({}, {})'.format(self.x, self.y)

    def __eq__(self, other):
        return (self.x, self.y) == (other.x, other.y)

    def __gt__(self, other):
        return (self.x, self.y) > (other.x, other.y)


# Create a dataset of Point instances
data = list(map(Point,
                cycle(islice(count(), 3)),
                islice(count(), 7)))
print('Data:')
pprint.pprint(data, width=35)
print()

# Try to group the unsorted data based on X values
# 未排序分组, 不起作用
print('Grouped, unsorted:')
for k, g in groupby(data, operator.attrgetter('x')):
    print(k, list(g))
print()

# Sort the data
data.sort()
print('Sorted:')
pprint.pprint(data, width=35)
print()

# Group the sorted data based on X values
# 排序后分组, 起作用了
print('Grouped, sorted:')
for k, g in groupby(data, operator.attrgetter('x')):
    print(k, list(g))
print()

# 输出
Data:
[(0, 0),
 (1, 1),
 (2, 2),
 (0, 3),
 (1, 4),
 (2, 5),
 (0, 6)]

Grouped, unsorted:
0 [(0, 0)]
1 [(1, 1)]
2 [(2, 2)]
0 [(0, 3)]
1 [(1, 4)]
2 [(2, 5)]
0 [(0, 6)]

Sorted:
[(0, 0),
 (0, 3),
 (0, 6),
 (1, 1),
 (1, 4),
 (2, 2),
 (2, 5)]

Grouped, sorted:
0 [(0, 0), (0, 3), (0, 6)]
1 [(1, 1), (1, 4)]
2 [(2, 2), (2, 5)]
```

#### 合并输入
`accumulate()`函数返回iterator对象, 元素为原始输入的合并数据
```python
from itertools import *

print(list(accumulate(range(5))))
print(list(accumulate('abcde')))

# 输出
[0, 1, 3, 6, 10]
['a', 'ab', 'abc', 'abcd', 'abcde']
```

`accumulate()`的合并函数可以自定义
```python
from itertools import *


def f(a, b):
    print(a, b)
    return b + a + b

print(list(accumulate('abcde', f)))

# 输出
a b
bab c
cbabc d
dcbabcd e
['a', 'bab', 'cbabc', 'dcbabcd', 'edcbabcde']
```

`product()`函数返回一个iterator对象, 元素为输入各个iterator对象的笛卡尔乘积
```python
from itertools import *
import pprint

FACE_CARDS = ('J', 'Q', 'K', 'A')
SUITS = ('\u2665', '\u2666', '\u2663', '\u2660')

DECK = list(
    product(
        chain(range(2, 11), FACE_CARDS),
        SUITS,
    )
)

for card in DECK:
    print('{:>2}{}'.format(*card), end=' ')
    if card[1] == SUITS[-1]:
        print()

# 输出
 2♥  2♦  2♣  2♠ 
 3♥  3♦  3♣  3♠ 
 4♥  4♦  4♣  4♠ 
 5♥  5♦  5♣  5♠ 
 6♥  6♦  6♣  6♠ 
 7♥  7♦  7♣  7♠ 
 8♥  8♦  8♣  8♠ 
 9♥  9♦  9♣  9♠ 
10♥ 10♦ 10♣ 10♠ 
 J♥  J♦  J♣  J♠ 
 Q♥  Q♦  Q♣  Q♠ 
 K♥  K♦  K♣  K♠ 
 A♥  A♦  A♣  A♠ 
```

### operator - 内置操作符的函数接口

#### 逻辑操作符
```python
from operator import *

a = -1
b = 5

print('a =', a)
print('b =', b)
print()

print('not_(a)     :', not_(a))
print('truth(a)    :', truth(a))
print('is_(a, b)   :', is_(a, b))
print('is_not(a, b):', is_not(a, b))

# 输出
a = -1
b = 5

not_(a)     : False
truth(a)    : True
is_(a, b)   : False
is_not(a, b): True
```

#### 比较操作符
```python
from operator import *

a = 1
b = 5.0

print('a =', a)
print('b =', b)
for func in (lt, le, eq, ne, ge, gt):
    print('{}(a, b): {}'.format(func.__name__, func(a, b)))

# 输出
a = 1
b = 5.0
lt(a, b): True
le(a, b): True
eq(a, b): False
ne(a, b): True
ge(a, b): False
gt(a, b): False
```

#### 算术操作符
```python
from operator import *

a = -1
b = 5.0
c = 2
d = 6

print('a =', a)
print('b =', b)
print('c =', c)
print('d =', d)

print('\nPositive/Negative:')
print('abs(a):', abs(a))
print('neg(a):', neg(a))
print('neg(b):', neg(b))
print('pos(a):', pos(a))
print('pos(b):', pos(b))

print('\nArithmetic:')
print('add(a, b)     :', add(a, b))
print('floordiv(a, b):', floordiv(a, b))
print('floordiv(d, c):', floordiv(d, c))
print('mod(a, b)     :', mod(a, b))
print('mul(a, b)     :', mul(a, b))
print('pow(c, d)     :', pow(c, d))
print('sub(b, a)     :', sub(b, a))
print('truediv(a, b) :', truediv(a, b))
print('truediv(d, c) :', truediv(d, c))

print('\nBitwise:')
print('and_(c, d)  :', and_(c, d))
print('invert(c)   :', invert(c))
print('lshift(c, d):', lshift(c, d))
print('or_(c, d)   :', or_(c, d))
print('rshift(d, c):', rshift(d, c))
print('xor(c, d)   :', xor(c, d))

# 输出
a = -1
b = 5.0
c = 2
d = 6

Positive/Negative:
abs(a): 1
neg(a): 1
neg(b): -5.0
pos(a): -1
pos(b): 5.0

Arithmetic:
add(a, b)     : 4.0
floordiv(a, b): -1.0
floordiv(d, c): 3
mod(a, b)     : 4.0
mul(a, b)     : -5.0
pow(c, d)     : 64
sub(b, a)     : 6.0
truediv(a, b) : -0.2
truediv(d, c) : 3.0

Bitwise:
and_(c, d)  : 2
invert(c)   : -3
lshift(c, d): 128
or_(c, d)   : 6
rshift(d, c): 1
xor(c, d)   : 4
```

#### 序列操作符
```python
from operator import *

a = [1, 2, 3]
b = ['a', 'b', 'c']

print('a =', a)
print('b =', b)

print('\nConstructive:')
print('  concat(a, b):', concat(a, b))

print('\nSearching:')
print('  contains(a, 1)  :', contains(a, 1))
print('  contains(b, "d"):', contains(b, "d"))
print('  countOf(a, 1)   :', countOf(a, 1))
print('  countOf(b, "d") :', countOf(b, "d"))
print('  indexOf(a, 5)   :', indexOf(a, 1))

print('\nAccess Items:')
print('  getitem(b, 1)                  :',
      getitem(b, 1))
print('  getitem(b, slice(1, 3))        :',
      getitem(b, slice(1, 3)))
print('  setitem(b, 1, "d")             :', end=' ')
setitem(b, 1, "d")
print(b)
print('  setitem(a, slice(1, 3), [4, 5]):', end=' ')
setitem(a, slice(1, 3), [4, 5])
print(a)

print('\nDestructive:')
print('  delitem(b, 1)          :', end=' ')
delitem(b, 1)
print(b)
print('  delitem(a, slice(1, 3)):', end=' ')
delitem(a, slice(1, 3))
print(a)

# 输出
a = [1, 2, 3]
b = ['a', 'b', 'c']

Constructive:
  concat(a, b): [1, 2, 3, 'a', 'b', 'c']

Searching:
  contains(a, 1)  : True
  contains(b, "d"): False
  countOf(a, 1)   : 1
  countOf(b, "d") : 0
  indexOf(a, 5)   : 0

Access Items:
  getitem(b, 1)                  : b
  getitem(b, slice(1, 3))        : ['b', 'c']
  setitem(b, 1, "d")             : ['a', 'd', 'c']
  setitem(a, slice(1, 3), [4, 5]): [1, 4, 5]

Destructive:
  delitem(b, 1)          : ['a', 'c']
  delitem(a, slice(1, 3)): [1]
```

#### 中间操作符
```python
from operator import *

a = -1
b = 5.0
c = [1, 2, 3]
d = ['a', 'b', 'c']
print('a =', a)
print('b =', b)
print('c =', c)
print('d =', d)
print()

a = iadd(a, b)
print('a = iadd(a, b) =>', a)
print()

c = iconcat(c, d)
print('c = iconcat(c, d) =>', c)

# 输出
a = -1
b = 5.0
c = [1, 2, 3]
d = ['a', 'b', 'c']

a = iadd(a, b) => 4.0

c = iconcat(c, d) => [1, 2, 3, 'a', 'b', 'c']
```

### contextlib - Context Manager 工具
contextlib模块用于对with语句进行控制. 
with语句比try/finally语句更简洁.任何类只用实现了`__enter()__`和`__exit()__`方法,都可以使用with语句. `__exit()__`方法会在with语句退出时调用, 即便有异常抛出
```python
class Context:

    def __init__(self):
        print('__init__()')

    def __enter__(self):
        print('__enter__()')
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        print('__exit__()')

with Context():
    print('Doing work in the context')

# 输出
__init__()
__enter__()
Doing work in the context
__exit__()
```

`__enter()__`方法可以返回一个对象, 作为with语句中的as对象.
```python
class WithinContext:

    def __init__(self, context):
        print('WithinContext.__init__({})'.format(context))

    def do_something(self):
        print('WithinContext.do_something()')

    def __del__(self):
        print('WithinContext.__del__')


class Context:

    def __init__(self):
        print('Context.__init__()')

    def __enter__(self):
        print('Context.__enter__()')
        return WithinContext(self)

    def __exit__(self, exc_type, exc_val, exc_tb):
        print('Context.__exit__()')

with Context() as c:
    c.do_something()

# 输出
Context.__init__()
Context.__enter__()
WithinContext.__init__(<__main__.Context object at 0x0000000000B1BF98>)
WithinContext.do_something()
Context.__exit__()
WithinContext.__del__
```

`__exit()__`方法参数为with语句中抛出的任何异常. 如果`__exit()__`返回True, 表示异常不需要抛出; 否则表示异常未处理, 需要抛出
```python
class Context:

    def __init__(self, handle_error):
        print('__init__({})'.format(handle_error))
        self.handle_error = handle_error

    def __enter__(self):
        print('__enter__()')
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        print('__exit__()')
        print('  exc_type =', exc_type)
        print('  exc_val  =', exc_val)
        print('  exc_tb   =', exc_tb)
        return self.handle_error

with Context(True):
    raise RuntimeError('error message handled')

print()

with Context(False):
    raise RuntimeError('error message propagated')

# 输出
__init__(True)
__enter__()
__exit__()
  exc_type = <class 'RuntimeError'>
  exc_val  = error message handled
  exc_tb   = <traceback object at 0x0000000000A9BCC8>

__init__(False)
__enter__()
__exit__()
  exc_type = <class 'RuntimeError'>
  exc_val  = error message propagated
  exc_tb   = <traceback object at 0x0000000000A9BCC8>
Traceback (most recent call last):
  File "L:/github/pymotw/pymotw-3/source/contextlib/contextlib_api_error.py", line 34, in <module>
    raise RuntimeError('error message propagated')
RuntimeError: error message propagated
```

#### Context Manager作为函数装饰器
ContextDecorator支持给函数添加装饰器作为context manager.
```python
import contextlib


class Context(contextlib.ContextDecorator):

    def __init__(self, how_used):
        self.how_used = how_used
        print('__init__({})'.format(how_used))

    def __enter__(self):
        print('__enter__({})'.format(self.how_used))
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        print('__exit__({})'.format(self.how_used))


@Context('as decorator')
def func(message):
    print(message)

print()
with Context('as context manager'):
    print('Doing work in the context')

print()
func('Doing work in the wrapped function')

# 输出
__init__(as decorator)

__init__(as context manager)
__enter__(as context manager)
Doing work in the context
__exit__(as context manager)

__enter__(as decorator)
Doing work in the wrapped function
__exit__(as decorator)
```

#### 从generator到context manager
在类中添加`__enter__()`和`__exit__()`方法,可将类转换为context manager支持类. 同时, `@contextmanager`装饰器可将一个generator函数转换为context manager支持的函数
```python
import contextlib


@contextlib.contextmanager
def make_context():
    print('  entering')
    try:
        yield {}
    except RuntimeError as err:
        print('  ERROR:', err)
    finally:
        print('  exiting')

print('Normal:')
with make_context() as value:
    print('  inside with statement:', value)

print('\nHandled error:')
with make_context() as value:
    raise RuntimeError('showing example of handling an error')

print('\nUnhandled error:')
with make_context() as value:
    raise ValueError('this exception is not handled')

# 输出
Normal:
  entering
  inside with statement: {}
  exiting

Handled error:
  entering
  ERROR: showing example of handling an error
  exiting

Unhandled error:
  entering
  exiting
Traceback (most recent call last):
  File "L:/github/pymotw/pymotw-3/source/contextlib/contextlib_contextmanager.py", line 32, in <module>
    raise ValueError('this exception is not handled')
ValueError: this exception is not handled
```

被`@contextmanager`装饰的函数返回的是`ContextDecorator`类的子类, 因此还可以用来装饰其他的函数
```python
import contextlib


@contextlib.contextmanager
def make_context():
    print('  entering')
    try:
        # Yield control, but not a value, because any value
        # yielded is not available when the context manager
        # is used as a decorator.
        yield
    except RuntimeError as err:
        print('  ERROR:', err)
    finally:
        print('  exiting')


@make_context()
def normal():
    print('  inside with statement')


@make_context()
def throw_error(err):
    raise err


print('Normal:')
normal()

print('\nHandled error:')
throw_error(RuntimeError('showing example of handling an error'))

print('\nUnhandled error:')
throw_error(ValueError('this exception is not handled'))

# 输出
Normal:
  entering
  inside with statement
  exiting

Handled error:
  entering
  ERROR: showing example of handling an error
  exiting

Unhandled error:
  entering
  exiting
Traceback (most recent call last):
  File "contextlib_contextmanager_decorator.py", line 43, in <mo
dule>
    throw_error(ValueError('this exception is not handled'))
  File ".../lib/python3.5/contextlib.py", line 30, in inner
    return func(*args, **kwds)
  File "contextlib_contextmanager_decorator.py", line 33, in thr
ow_error
    raise err
ValueError: this exception is not handled
```

#### 关闭打开的句柄
有些类没有定义`__enter()__`和`__exit()__`方法, 而是`close()`方法来释放资源.这种情况下, 我们可以利用`contextlib.closing()`进行转换
```python
import contextlib


class Door:

    def __init__(self):
        print('  __init__()')
        self.status = 'open'

    def close(self):
        print('  close()')
        self.status = 'closed'

print('Normal Example:')
with contextlib.closing(Door()) as door:
    print('  inside with statement: {}'.format(door.status))
print('  outside with statement: {}'.format(door.status))

print('\nError handling example:')
try:
    with contextlib.closing(Door()) as door:
        print('  raising from inside with statement')
        raise RuntimeError('error message')
except Exception as err:
    print('  Had an error:', err)

# 输出
Normal Example:
  __init__()
  inside with statement: open
  close()
  outside with statement: closed

Error handling example:
  __init__()
  raising from inside with statement
  close()
  Had an error: error message
```

#### 异常忽略
有时候, 我们会对抛出的异常进行忽略. 这一般通过try/except语句, 并在except部分pass来实现. 这也可以通过`contextlib.suppress()`来实现.

```python
import contextlib


class NonFatalError(Exception):
    pass


def non_idempotent_operation():
    raise NonFatalError(
        'The operation failed because of existing state'
    )


with contextlib.suppress(NonFatalError):
    print('trying non-idempotent operation')
    non_idempotent_operation()
    print('succeeded!')		#异常抛出, 此语句不会输出了

print('done')

# 输出
trying non-idempotent operation
done
```

#### 重定向输出流
`contextlib.redirect_stdout()`和`contextlib.redirect_stderr()`函数可将stdout和stderr重定向到其他输出流上.

```python
from contextlib import redirect_stdout, redirect_stderr
import io
import sys


def misbehaving_function(a):
    sys.stdout.write('(stdout) A: {!r}\n'.format(a))
    sys.stderr.write('(stderr) A: {!r}\n'.format(a))


capture = io.StringIO()
with redirect_stdout(capture), redirect_stderr(capture):
    misbehaving_function(5)

print(capture.getvalue())

# 输出
(stdout) A: 5
(stderr) A: 5
```

**注意: 此两个函数针对全局有效, 需要慎重使用. 另外, 这两个函数不是线程安全的, 会被其他操作的输出流打断**

#### 动态context manager 栈
大多数情况下, context manager作用在一个对象上. 但有时候, 我们希望context manager作用在多个动态创建的对象上, 这时候,就需要利用`ExitStack`了. 
```python
import contextlib


@contextlib.contextmanager
def make_context(i):
    print('{} entering'.format(i))
    yield {}
    print('{} exiting'.format(i))


def variable_stack(n, msg):
    with contextlib.ExitStack() as stack:
        for i in range(n):
            stack.enter_context(make_context(i))
        print(msg)


variable_stack(2, 'inside context')

# 输出
0 entering
1 entering
inside context
1 exiting
0 exiting
```

注册在`ExitStack`中的任何一个对象抛出的异常都会被前一个对象捕获. 