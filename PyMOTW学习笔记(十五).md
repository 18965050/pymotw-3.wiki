## 开发工具

### pydoc - 模块在线帮助
Unix/Linux环境下通过`pydoc <查看对象>`; Windows环境下通过`python -m pydoc <查看对象>`来生成doc文件.
`pydoc -w <查看对象>`生成一个html文件

### doctest - 通过文档进行测试
doctest模块用于执行文档中的测试代码并和输出进行判断. 
```python
def my_function(a, b):
    """
    >>> my_function(2, 3)
    6
    >>> my_function('a', 3)
    'aaa'
    """
    return a * b
```

使用如下命令来执行doctest
```python
python -m doctest -v doctest_simple.py
```

doctest会将`>>>`作为测试开始符, 以空行或下一个`>>>`作为测试结束,进行测试.明白这个规则后, 我们也可以在doctest中添加doc
```python
def my_function(a, b):
    """Returns a * b.

    Works with numbers:

    >>> my_function(2, 3)
    6

    and strings:

    >>> my_function('a', 3)
    'aaa'
    """
    return a * b
```

#### 处理不可预测的输出
有时候, 我们使用doctest生成的输出是不可预测的, 比如随机数等等. 这种情况下我们可以通过省略号(...)来解决这个问题
```python
class MyClass:
    pass


def unpredictable(obj):
    """Returns a new list containing obj.

    >>> unpredictable(MyClass()) #doctest: +ELLIPSIS
    [<doctest_ellipsis.MyClass object at 0x...>]
    """
    return [obj]
```

但有时候, 我们又需要使用这种不确定的值,比如dict中元素的顺序, 遍历时由于hash不一样导致元素的排序也不同. 这种情况下, 我们就不能判断第一个值应该为什么. 这种情况下,我们可以转换思路
```python
import collections


def group_by_length(words):
    """Returns a dictionary grouping words into sets by length.

    >>> grouped = group_by_length([ 'python', 'module', 'of',
    ... 'the', 'week' ])
    >>> grouped == { 2:set(['of']),
    ...              3:set(['the']),
    ...              4:set(['week']),
    ...              6:set(['python', 'module']),
    ...              }
    True

    """
    d = collections.defaultdict(set)
    for word in words:
        d[len(word)].add(word)
    return d
```

上述例子中通过编写两个doctest, 并判断结果是否相同来解决这个问题. 

#### Traceback
traceback是doctest对另一种不确定输出做的妥协处理, 这个适用在异常抛出的情况. 由于异常抛出打印的堆栈信息随着文件系统或位置不同而不同. 因此doctest在碰到包含`Traceback (most recent call last):`或`Traceback (innermost last):`行的时候会忽略掉后面的异常堆栈信息
```python
def this_raises():
    """This function always raises an exception.

    >>> this_raises()
    Traceback (most recent call last):
    RuntimeError: here is the error

    >>> this_raises()
    Traceback (innermost last):
    RuntimeError: here is the error
    """
    raise RuntimeError('here is the error')
```

#### 空白
有时候, 输出会包含空白行,tab等等. 而空白行在doctest是用于测试片段结束符使用的. 这种情况下, 我们可以通过`<BLANKLINE>`来替代空白行
```python
def double_space(lines):
    """Prints a list of lines double-spaced.

    >>> double_space(['Line one.', 'Line two.'])
    Line one.
    <BLANKLINE>
    Line two.
    <BLANKLINE>
    """
    for l in lines:
        print(l)
        print()
```

另一个doctest的陷阱在于空白字符. 你可能不太注意, 但doctest并不会主动删除空白字符, 从而导致测试不通过.使用`REPORT_NDIFF`可忽略掉多余的空白字符
```python
def my_function(a, b):
    """
    >>> my_function(2, 3) #doctest: +REPORT_NDIFF
    6 # 注意, 这里多个个空白字符
    >>> my_function('a', 3)
    'aaa'
    """
    return a * b
```

#### 测试位置
doctest也不一定只能对函数进行测试, 它可在模块的任何地方. 甚至不再同一个模块中. doctest会查询模块级别的`__test__`属性并用其定位不再同一模块中的测试. 
```python
# doctest_private_tests_external.py
"""
>>> my_function(['A', 'B', 'C'], 2)
['A', 'B', 'C', 'A', 'B', 'C']
"""

# doctest_private_tests.py
import doctest_private_tests_external

__test__ = {
    'numbers': """
>>> my_function(2, 3)
6

>>> my_function(2.0, 3)
6.0
""",

    'strings': """
>>> my_function('a', 3)
'aaa'

>>> my_function(3, 'a')
'aaa'
""",

    'external': doctest_private_tests_external,
}


def my_function(a, b):
    """Returns a * b
    """
    return a * b
```

#### 测试运行

##### 以模块作为单位运行
可通过`doctest.testmod()`来以模块作为单位运行

##### 以文件作为单位运行
可通过`doctest.testfile()`来以文件作为单位运行, 此文件不一定为python脚本

#### 结合unittest
unittest提供了`DocTestSuite`和`DocFileSuite`, 使得unittest可以运行doctest
```python
import doctest
import unittest

import doctest_simple

suite = unittest.TestSuite()
suite.addTest(doctest.DocTestSuite(doctest_simple))
suite.addTest(doctest.DocFileSuite('doctest_in_help.txt'))

runner = unittest.TextTestRunner(verbosity=2)
runner.run(suite)
```

#### 测试上下文
doctest中的每个测试都有个上下文的概念. 不同的测试上下文相互隔离. 
```python
class TestGlobals:

    def one(self):
        """
        >>> var = 'value'
        >>> 'var' in globals()
        True
        """

    def two(self):
        """
        >>> 'var' in globals()
        False
        """
```

但这并不是说不同测试用例不能相互交流, 测试结果是可以共享的.
```python
_module_data = {}


class TestGlobals:

    def one(self):
        """
        >>> TestGlobals().one()
        >>> 'var' in _module_data
        True
        """
        _module_data['var'] = 'value'

    def two(self):
        """
        >>> 'var' in _module_data
        False
        """
```

### trace 
trace模块会跟踪脚本的运行, 产生覆盖率报告

#### trace执行
```python
python3 -m trace --ignore-dir=.../lib/python3.5 --trace trace_example/main.py
```

#### 覆盖率包括
```python
python3 -m trace --count trace_example/main.py
```

### traceback
traceback模块用于异常堆栈信息的获取

### cgitb
cgitb模块能比traceback模块提供更详细的异常堆栈信息. 使用时, 需要
```python
import cgitb
cgitb.enable(format='text')
```

### pdb 
pdb模块提供了端点调试的功能

### profile和pstats
这两个模块提供了性能分析的功能

#### 运行profiler
```python
import profile


def fib(n):
    # from literateprograms.org
    # http://bit.ly/hlOQ5m
    if n == 0:
        return 0
    elif n == 1:
        return 1
    else:
        return fib(n - 1) + fib(n - 2)


def fib_seq(n):
    seq = []
    if n > 0:
        seq.extend(fib_seq(n - 1))
    seq.append(fib(n))
    return seq


profile.run('print(fib_seq(20)); print()')

# 输出
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597, 2584, 4181, 6765]

         57359 function calls (69 primitive calls) in 0.094 seconds

   Ordered by: standard name

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
       21    0.000    0.000    0.000    0.000 :0(append)
        1    0.000    0.000    0.094    0.094 :0(exec)
       20    0.000    0.000    0.000    0.000 :0(extend)
        2    0.000    0.000    0.000    0.000 :0(print)
        1    0.000    0.000    0.000    0.000 :0(setprofile)
        1    0.000    0.000    0.094    0.094 <string>:1(<module>)
        1    0.000    0.000    0.094    0.094 profile:0(print(fib_seq(20)); print())
        0    0.000             0.000          profile:0(profiler)
 57291/21    0.094    0.000    0.094    0.004 profile_fibonacci_raw.py:11(fib)
     21/1    0.000    0.000    0.094    0.094 profile_fibonacci_raw.py:22(fib_seq)
```

#### 在context中运行
有时候, 使用`run()`方法会构造一个复杂的表达式, 这时候,  我们可以通过`runctx()`来简化处理
```python
import profile
from profile_fibonacci_memoized import fib, fib_seq

if __name__ == '__main__':
    profile.runctx(
        'print(fib_seq(n)); print()',
        globals(),
        {'n': 20},
    )
```

#### 使用pstats来保存profile统计结果
```python
import cProfile as profile
import pstats
from profile_fibonacci_memoized import fib, fib_seq

# Create 5 set of stats
for i in range(5):
    filename = 'profile_stats_{}.stats'.format(i)
    profile.run('print({}, fib_seq(20))'.format(i), filename)

# Read all 5 stats files into a single object
stats = pstats.Stats('profile_stats_0.stats')
for i in range(1, 5):
    stats.add('profile_stats_{}.stats'.format(i))

# Clean up filenames for the report
stats.strip_dirs()

# Sort the statistics by the cumulative time spent
# in the function
stats.sort_stats('cumulative')

stats.print_stats()
```

### timeit
timeit模块是一个用于对python代码片段进行执行耗时统计的工具. 其利用平台独特的计时工具来提供精确的计时功能. 它会去掉应用启动和停止阶段时间成本,并采用重复执行并求平均值的方式来计算代码执行耗时. 
timeit模块中的Timer构造函数接收要执行的语句以及setup参数(一般用于初始化)
```python
import timeit

# using setitem
t = timeit.Timer("print('main statement')", "print('setup')")

print('TIMEIT:')
print(t.timeit(2))

print('REPEAT:')
print(t.repeat(3, 2))
```

### tabnanny
tabnanny模块用于扫描python源码并找出可疑的indent地方

### compileall
compileall模块用于编译python源码并生成pyc文件
```python
import compileall
import glob

print('Before:', glob.glob('examples/__pycache__/*'))
print()

compileall.compile_dir('examples')

print('\nAfter:', glob.glob('examples/__pycache__/*'))
```

`compileall.compile_dir()`可以使用rx参数来进行正则过滤

也可以将要编译的模块或目录放到`sys.path`中, 通过`compileall.compile_path()`来编译

单个文件可以通过`compileall.compile_file()`来进行

### pyclbr
pyclbr可以扫描python源码,找出类和独立的函数等等. 

```python
import pyclbr
import os
from operator import itemgetter


def show_class(name, class_data):
    print('Class:', name)
    filename = os.path.basename(class_data.file)
    print('\tFile: {0} [{1}]'.format(
        filename, class_data.lineno))
    show_super_classes(name, class_data)
    show_methods(name, class_data)
    print()


def show_methods(class_name, class_data):
    for name, lineno in sorted(class_data.methods.items(),
                               key=itemgetter(1)):
        print('\tMethod: {0} [{1}]'.format(name, lineno))


def show_super_classes(name, class_data):
    super_class_names = []
    for super_class in class_data.super:
        if super_class == 'object':
            continue
        if isinstance(super_class, str):
            super_class_names.append(super_class)
        else:
            super_class_names.append(super_class.name)
    if super_class_names:
        print('\tSuper classes:', super_class_names)


example_data = pyclbr.readmodule('pyclbr_example')

for name, class_data in sorted(example_data.items(),
                               key=lambda x: x[1].lineno):
    show_class(name, class_data)
```