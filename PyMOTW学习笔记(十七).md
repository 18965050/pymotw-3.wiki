## 语言工具

### warning
warning是基于过滤器的设置来进行处理的. 一个过滤器由5部分组成: action, message, category, module,和 line number. 
- message: 和warning内容匹配的正则
- category: 异常类的名称
- module: 产生warning模块的正则匹配
- line number: 用来修改特定warning的处理

当一个warning产生时, 其用来匹配所有注册的filter. 当第一个filter匹配上后, filter的action就会被触发. 如果没有filter被匹配上, 默认的action会被触发. 
warning filter action见下:
![warning-filter-actions](attachment/img/17/warning-filter-actions.png) 

```python
import warnings

print('Before the warning')
warnings.warn('This is a warning message')
print('After the warning')

# 输出
Before the warning
L:/github/pymotw/pymotw-3/source/warnings/warnings_warn.py:13: UserWarning: This is a warning message
  warnings.warn('This is a warning message')
After the warning
```

上述的例子中, 没有注册filter, 因此warning被默认处理了, 其会一直执行脚本完成, 我们也可以添加一个filter, 将UserWaring转换为异常抛出(error action)
```python
import warnings

warnings.simplefilter('error', UserWarning)

print('Before the warning')
warnings.warn('This is a warning message')
print('After the warning')		#这条语句不会被执行

# 输出
Before the warning
Traceback (most recent call last):
  File "L:/github/pymotw/pymotw-3/source/warnings/warnings_warn_raise.py", line 15, in <module>
    warnings.warn('This is a warning message')
UserWarning: This is a warning message
```

#### 匹配过滤
要过滤更复杂的规则, 可以使用`filterwarnings()`.
```python
import warnings

warnings.filterwarnings('ignore', '.*do not.*',)

warnings.warn('Show this message')
warnings.warn('Do not show this message')

# 输出
L:/github/pymotw/pymotw-3/source/warnings/warnings_filterwarnings_message.py:14: UserWarning: Show this message
  warnings.warn('Show this message')
```

#### 重复warning
默认情况下, 多个相同类型的warning只会在第一次出现时打印, 我们可以通过设置action为always来重复.
```python
import warnings

warnings.simplefilter('always', UserWarning)

warnings.warn('This is a warning!')
warnings.warn('This is a warning!')
warnings.warn('This is a warning!')

# 输出
L:/github/pymotw/pymotw-3/source/warnings/warnings_once.py:14: UserWarning: This is a warning!
  warnings.warn('This is a warning!')
L:/github/pymotw/pymotw-3/source/warnings/warnings_once.py:15: UserWarning: This is a warning!
  warnings.warn('This is a warning!')
L:/github/pymotw/pymotw-3/source/warnings/warnings_once.py:16: UserWarning: This is a warning!
  warnings.warn('This is a warning!')
```

#### 改变消息分发
默认情况下, warning输出到sys.stderr模块中, 我们可以通过修改`showwarning()`来改变其输出流

### abc - 抽象基础类
abc模块比使用`hasattr()`来进行属性或方法校验根据的严格. 
使用的话, 先定义一个抽象基类
```python
import abc

class PluginBase(metaclass=abc.ABCMeta):

    @abc.abstractmethod
    def load(self, input):
        """Retrieve data from the input source
        and return an object.
        """

    @abc.abstractmethod
    def save(self, output, data):
        """Save the data object to the output."""
```

实现具体类有两种方式:
- 通过类注册

```python
import abc
from abc_base import PluginBase


class LocalBaseClass:
    pass


@PluginBase.register
class RegisteredImplementation(LocalBaseClass):

    def load(self, input):
        return input.read()

    def save(self, output, data):
        return output.write(data)


if __name__ == '__main__':
    print('Subclass:', issubclass(RegisteredImplementation,
                                  PluginBase))
    print('Instance:', isinstance(RegisteredImplementation(),
                                  PluginBase))

# 输出
Subclass: True
Instance: True
```

- 通过类继承

```python
import abc
from abc_base import PluginBase


class SubclassImplementation(PluginBase):

    def load(self, input):
        return input.read()

    def save(self, output, data):
        return output.write(data)


if __name__ == '__main__':
    print('Subclass:', issubclass(SubclassImplementation,
                                  PluginBase))
    print('Instance:', isinstance(SubclassImplementation(),
                                  PluginBase))
```

类继承方式比类注册方式直观, 但有个小问题: 当通过基类的`__subclasses__()`获取所有继承的子类时, 类继承方式不认识类注册方式注册的子类. 


#### 辅助基类
除了通过`metaclass`这种方式来设置元类外, 还可以通过继承`abc.ABC`这种方式来设置元类. 
```python
class PluginBase(abc.ABC):
```

#### 未完全实现
当子类未完全实现抽象方法时, 不能被实例化
```python
import abc
from abc_base import PluginBase


class SubclassImplementation(PluginBase):

    def load(self, input):
        return input.read()


if __name__ == '__main__':
    print('Subclass:', issubclass(SubclassImplementation,
                                  PluginBase))
    print('Instance:', isinstance(SubclassImplementation(),
                                  PluginBase))

# 输出
Traceback (most recent call last):
  File "L:/github/pymotw/pymotw-3/source/abc/abc_subclass.py", line 24, in <module>
    SubclassImplementation()
TypeError: Can't instantiate abstract class SubclassImplementation with abstract methods save
````

#### 抽象基类中的实现方法
抽象基类中也可以有实现方法, 子类可以通过`super()`的方式调用. 

#### dis - python字节码反编译
对应下面的语句,
```python
my_dict = {'a': 1}
```
可通过运行`python -m dis dis_simple.py`来获取反编译过程
```python
4           0 LOAD_CONST               0 ('a')
              3 LOAD_CONST               1 (1)
              6 BUILD_MAP                1
              9 STORE_NAME               0 (my_dict)
             12 LOAD_CONST               2 (None)
             15 RETURN_VALUE
```

### inspect - 查看活着的对象
inspect模块是python中强大的反射模块

#### 模块信息
使用`getmoduleinfo()`获取模块信息. 
```python
import imp
import inspect
import sys

if len(sys.argv) >= 2:
    filename = sys.argv[1]
else:
    filename = 'example.py'

try:
    (name, suffix, mode, mtype) = inspect.getmoduleinfo(filename)
except TypeError:
    print('Could not determine module type of {}'.format(
        filename))
else:
    mtype_name = {
        imp.PY_SOURCE: 'source',
        imp.PY_COMPILED: 'compiled',
    }.get(mtype, mtype)

    mode_description = {
        'rb': '(read-binary)',
        'U': '(universal newline)',
    }.get(mode, '')

    print('NAME   :', name)
    print('SUFFIX :', suffix)
    print('MODE   :', mode, mode_description)
    print('MTYPE  :', mtype_name)

# 输出
$ python3 inspect_getmoduleinfo.py example.py

NAME   : example
SUFFIX : .py
MODE   : r
MTYPE  : source

$ python3 inspect_getmoduleinfo.py readme.txt

Could not determine module type of readme.txt

$ python3 inspect_getmoduleinfo.py notthere.pyc

NAME   : notthere
SUFFIX : .pyc
MODE   : rb (read-binary)
MTYPE  : compiled
```

#### 反射模块
```python
import inspect

import example

for name, data in inspect.getmembers(example):
    if name.startswith('__'):
        continue
    print('{} : {!r}'.format(name, data))

# 输出
A : <class 'example.A'>
B : <class 'example.B'>
instance_of_a : <example.A object at 0x000000000106B9E8>
module_level_function : <function module_level_function at 0x0000000001043C80>
```

`inspect.getmember()`方法还有个过滤器参数
```python
import inspect

import example

for name, data in inspect.getmembers(example, inspect.isclass):
    print('{} : {!r}'.format(name, data))
```

#### 反射类
```python
import inspect
from pprint import pprint

import example

pprint(inspect.getmembers(example.A, inspect.isfunction))

# 输出
[('__init__', <function A.__init__ at 0x000000000103C488>),
 ('get_name', <function A.get_name at 0x000000000103C510>)]
```

注意, 不要使用`inspect.ismethod`来过滤, `inspect.ismethod`反射对象的方法,而不是类的方法

#### 反射对象
```python
import inspect
from pprint import pprint

import example

a = example.A(name='inspect_getmembers')
pprint(inspect.getmembers(a, inspect.ismethod))

# 输出
[('__init__', <bound method A.__init__ of <example.A object at 0
x1018b21d0>>),
 ('get_name', <bound method A.get_name of <example.A object at 0
x1018b21d0>>)]
```

#### 获取`__doc__`
```python
import inspect
import example

print('B.__doc__:')
print(example.B.__doc__)
print()
print('getdoc(B):')
print(inspect.getdoc(example.B))

# 输出
B.__doc__:
This is the B class.
    It is derived from A.


getdoc(B):
This is the B class.
It is derived from A.
```

还可以通过`inspect.getcomments()`来获取某个对象的文档
```python
import inspect
import example

print(inspect.getcomments(example.B.do_something))
```

#### 获取源码
```python
import inspect
import example

print(inspect.getsource(example.A))

# 输出
class A(object):
    """The A class."""

    def __init__(self, name):
        self.name = name

    def get_name(self):
        "Returns the name of the instance."
        return self.name
```

另外, `inspect.getsourcelines()`会将源码返回到多个字符串中. 

#### 方法和函数签名
```python
import inspect
import example

sig = inspect.signature(example.module_level_function)
print('module_level_function{}'.format(sig))

print('\nParameter details:')
for name, param in sig.parameters.items():
    if param.kind == inspect.Parameter.POSITIONAL_ONLY:
        print('  {} (positional-only)'.format(name))
    elif param.kind == inspect.Parameter.POSITIONAL_OR_KEYWORD:
        if param.default != inspect.Parameter.empty:
            print('  {}={!r}'.format(name, param.default))
        else:
            print('  {}'.format(name))
    elif param.kind == inspect.Parameter.VAR_POSITIONAL:
        print('  *{}'.format(name))
    elif param.kind == inspect.Parameter.KEYWORD_ONLY:
        if param.default != inspect.Parameter.empty:
            print('  {}={!r} (keyword-only)'.format(
                name, param.default))
        else:
            print('  {} (keyword-only)'.format(name))
    elif param.kind == inspect.Parameter.VAR_KEYWORD:
        print('  **{}'.format(name))

# 输出
module_level_function(arg1, arg2='default', *args, **kwargs)

Parameter details:
  arg1
  arg2='default'
  *args
  **kwargs
```

#### 类继承
`inspect.getclasstree()`用于获取类的继承树

#### 方法解析顺序
`inspect.getmro()`获取类调用的mro顺序

