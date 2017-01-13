## 运行时特性

### site
site模块处理和python安装相关的配置, 比如import path

site模块在python解释器启动时被加载进来, 其会加载和site相关的信息到sys.path中. 在windows系统中, 这个(site相关)是lib/site-packages,在linux系统中, 这个是lib/python$version/site-packages

```python
import sys
import os
import site

if 'Windows' in sys.platform:
    SUFFIXES = [
        '',
        'lib/site-packages',
    ]
else:
    SUFFIXES = [
        'lib/python{}/site-packages'.format(sys.version[:3]),
        'lib/site-python',
    ]

print('Path prefixes:')
for p in site.PREFIXES:
    print('  ', p)

for prefix in sorted(set(site.PREFIXES)):
    print()
    print(prefix)
    for suffix in SUFFIXES:
        print()
        print(' ', suffix)
        path = os.path.join(prefix, suffix).rstrip(os.sep)
        print('   exists :', os.path.exists(path))
        print('   in path:', path in sys.path)

# 输出
Path prefixes:
   D:\installed\Python35
   D:\installed\Python35

D:\installed\Python35

  lib/python3.5/site-packages
   exists : False
   in path: False

  lib/site-python
   exists : False
   in path: False
```

#### 用户目录
除了全局的site-packages路径外, `site`模块还负责将用户特有的site路径添加到import path中. 
```python
import site

print('Base:', site.USER_BASE)
print('Site:', site.USER_SITE)

# 输出
Base: C:\Users\lvchenggang\AppData\Roaming\Python
Site: C:\Users\lvchenggang\AppData\Roaming\Python\Python35\site-packages
```

`site.USER_BASE`可通过环境变量`PYTHONUSERBASE`的设置来修改.比如上面的例子
```python
$ PYTHONUSERBASE=/tmp/$USER python3 site_user_base.py

Base: /tmp/dhellmann
Site: /tmp/dhellmann/lib/python3.5/site-packages
```

用户路径出于安全考虑在某些情况下可以被屏蔽. 比如以`python -s`就可以屏蔽. 要查看用户路径是否被屏蔽, 可通过获取`site.ENABLE_USER_SITE`得知
```python
import site

status = {
    None: 'Disabled for security',
    True: 'Enabled',
    False: 'Disabled by command-line option',
}

print('Flag   :', site.ENABLE_USER_SITE)
print('Meaning:', status[site.ENABLE_USER_SITE])

# 输出
$ python3 site_enable_user_site.py

Flag   : True
Meaning: Enabled

$ python3 -s site_enable_user_site.py

Flag   : False
Meaning: Disabled by command-line option
```

#### 路径配置文件
路径配置文件指的是.pth文件.文件遵循的配置规则为:
- 绝对或相对路径
- 一条python可自行的语句,语句要以import语句开头
- 空白行, 这个会忽略
- 以井号(#)开头的表示注释

`site.addsitedir()`可用来将新的路径添加到搜索路径中
```python
import site
import os
import sys

script_directory = os.path.dirname(__file__)
module_directory = os.path.join(script_directory, sys.argv[1])

try:
    import mymodule
except ImportError as err:
    print('Could not import mymodule:', err)

print()
before_len = len(sys.path)
site.addsitedir(module_directory)
print('New paths:')
for p in sys.path[before_len:]:
    print(p.replace(os.getcwd(), '.'))  # shorten dirname

print()
import mymodule

# 输出
Could not import mymodule: No module named 'mymodule'

New paths:
./with_modules

Loaded mymodule from with_modules/mymodule.py
```

如果`site.addsitedir()`参数不是一个模块或目录, 而是.pth文件, 则.pth文件中所有的模块和目录都会被导入进来

#### 取消site模块下载
可以通过`python -S`来取消整个site模块的加载


### sys - 系统相关的配置

#### python解释器配置

##### 版本信息
```python
import sys

print('Version info:')
print()
print('sys.version      =', repr(sys.version))
print('sys.version_info =', sys.version_info)
print('sys.hexversion   =', hex(sys.hexversion))
print('sys.api_version  =', sys.api_version)

# 输出
Version info:

sys.version      = '3.5.1 (v3.5.1:37a07cee5969, Dec  6 2015, 01:54:25) [MSC v.1900 64 bit (AMD64)]'
sys.version_info = sys.version_info(major=3, minor=5, micro=1, releaselevel='final', serial=0)
sys.hexversion   = 0x30501f0
sys.api_version  = 1013
```

##### 平台信息
`sys.platform`可用于获取平台信息
```python
import sys

print('This interpreter was built for:', sys.platform)

# 输出
This interpreter was built for: win32
```

##### 解释器实现信息
```python
import sys


print('Name:', sys.implementation.name)
print('Version:', sys.implementation.version)
print('Cache tag:', sys.implementation.cache_tag)

# 输出
Name: cpython
Version: sys.version_info(major=3, minor=5, micro=1, releaselevel='final', serial=0)
Cache tag: cpython-35
```

##### 解释器命令选项
![cpython-cmd-option-flags](attachment/img/16/cpython-cmd-option-flags.png) 

这些标志可通过`sys.flags`来获取
```python
import sys

if sys.flags.bytes_warning:
    print('Warning on bytes/str errors')
if sys.flags.debug:
    print('Debuging')
if sys.flags.inspect:
    print('Will enter interactive mode after running')
if sys.flags.optimize:
    print('Optimizing byte-code')
if sys.flags.dont_write_bytecode:
    print('Not writing byte-code files')
if sys.flags.no_site:
    print('Not importing "site"')
if sys.flags.ignore_environment:
    print('Ignoring environment')
if sys.flags.verbose:
    print('Verbose mode')

# 输出
$ python3 -S -E -b sys_flags.py

Warning on bytes/str errors
Not importing "site"
Ignoring environment
```

##### 获取默认的unicode信息
```python
import sys

print('Default encoding     :', sys.getdefaultencoding())
print('File system encoding :', sys.getfilesystemencoding())

# 输出
Default encoding     : utf-8
File system encoding : mbcs
```

##### 交互式的提示符
交互式的提示符保存在`sys.ps1`和`sys.ps2`中

##### displayhook
`sys.displayhook`用在交互式的控制台中, 用于显示上传输入得到的结果

##### python安装位置
安装位置可通过`sys.executable`和`sys.prefix`来获取到
```python
import sys

print('Interpreter executable:', sys.executable)
print('Installation prefix   :', sys.prefix)

# 输出
Interpreter executable: D:\installed\Python35\python.exe
Installation prefix   : D:\installed\Python35
```

#### 运行时环境

##### 命令行参数
命令行参数可通过`sys.argv`来获取,这个包含运行的脚本本身(argv[0]), 参数实际为argv[1:]

##### 输入和输出流
`sys.stdin`,`sys.stdout`,`sys.stderr`

##### 程序退出状态
`sys.exit()`

#### 内存管理和限制

##### 引用计数
`sys.getrefcount()`可以轻松的获取某个对象的引用计数
```python
import sys

one = []
print('At start         :', sys.getrefcount(one))
two = one
print('Second reference :', sys.getrefcount(one))
del two
print('After del        :', sys.getrefcount(one))

# 输出
At start         : 2
Second reference : 3
After del        : 2
```

##### 对象大小
`sys.getsizeof()`返回对象的大小
```python
import sys


class MyClass:
    pass


objects = [
    [], (), {}, 'c', 'string', b'bytes', 1, 2.3,
    MyClass, MyClass(),
]

for obj in objects:
    print('{:>10} : {}'.format(type(obj).__name__,
                               sys.getsizeof(obj)))

# 输出
      list : 64
     tuple : 48
      dict : 288
       str : 50
       str : 55
     bytes : 38
       int : 28
     float : 24
      type : 1016
   MyClass : 56
```

注意, 一个自定义对象的大小并不包含其属性值的大小, 我们可以通过重载`__sizeof__()`方法来自己计算其大小
```python
import sys


class WithAttributes:
    def __init__(self):
        self.a = 'a'
        self.b = 'b'
        return

    def __sizeof__(self):
        return object.__sizeof__(self) + \
            sum(sys.getsizeof(v) for v in self.__dict__.values())


my_inst = WithAttributes()
print(sys.getsizeof(my_inst))

# 输出
156
```

##### 递归
可以通过`sys.setrecursionlimit()`和`sys.getrecursionlimit()`获取递归层级

##### 最大值, 浮点数, 整形相关

##### 字节顺序
可通过`sys.byteorder`来获取字节顺序

#### 异常处理

##### 全局异常捕获
一般情况下, 应用会定义一个全局的异常捕获, 用于捕获底层抛出的异常. 则也可以通过`sys.exceptbook`全局钩子函数来注册.
```python
import sys


def my_excepthook(type, value, traceback):
    print('Unhandled error:', type, value)

sys.excepthook = my_excepthook

print('Before exception')

raise RuntimeError('This is the error message')

print('After exception')

# 输出
Before exception
Unhandled error: <class 'RuntimeError'> This is the error message
```

##### 获取当前异常信息
当前异常信息可通过`sys.exc_info()`获取.这个方法是线程安全的
```python
import sys
import threading
import time


def do_something_with_exception():
    exc_type, exc_value = sys.exc_info()[:2]
    print('Handling {} exception with message "{}" in {}'.format(
        exc_type.__name__, exc_value,
        threading.current_thread().name))


def cause_exception(delay):
    time.sleep(delay)
    raise RuntimeError('This is the error message')


def thread_target(delay):
    try:
        cause_exception(delay)
    except:
        do_something_with_exception()


threads = [
    threading.Thread(target=thread_target, args=(0.3,)),
    threading.Thread(target=thread_target, args=(0.1,)),
]

for t in threads:
    t.start()
for t in threads:
    t.join()

# 输出
Handling RuntimeError exception with message "This is the error message" in Thread-2
Handling RuntimeError exception with message "This is the error message" in Thread-1
```

#### 低阶线程支持

##### 线程切换间隔
python使用GIL来管理各个线程. GIL会依据一定的时间间隔进行线程切换. 这个值默认为5ms, 但可以通过`sys.getswitchinterval()`和`sys.setswitchinterval()`来获取和切换
```python
import sys
import threading
from queue import Queue


def show_thread(q):
    for i in range(5):
        for j in range(1000000):
            pass
        q.put(threading.current_thread().name)
    return


def run_threads():
    interval = sys.getswitchinterval()
    print('interval = {:0.3f}'.format(interval))
    q = Queue()
    threads = [
        threading.Thread(target=show_thread,
                         name='T{}'.format(i),
                         args=(q,))
        for i in range(3)
    ]
    for t in threads:
        t.setDaemon(True)
        t.start()
    for t in threads:
        t.join()
    while not q.empty():
        print(q.get(), end=' ')
    print()
    return


for interval in [0.001, 0.1]:
    sys.setswitchinterval(interval)
    run_threads()
    print()

# 输出
interval = 0.001
T0 T2 T1 T0 T2 T1 T2 T0 T1 T2 T0 T1 T0 T2 T1 

interval = 0.100
T0 T0 T0 T0 T0 T1 T1 T1 T1 T1 T2 T2 T2 T2 T2 
```

#### 线程debug 
`sys._current_frame()`可以很容易定位出线程运行的情况, 检测死锁问题等等
```python
import sys
import threading
import time

io_lock = threading.Lock()
blocker = threading.Lock()


def block(i):
    t = threading.current_thread()
    with io_lock:
        print('{} with ident {} going to sleep'.format(
            t.name, t.ident))
    if i:
        blocker.acquire()  # acquired but never released
        time.sleep(0.2)
    with io_lock:
        print(t.name, 'finishing')
    return

# Create and start several threads that "block"
threads = [
    threading.Thread(target=block, args=(i,))
    for i in range(3)
]
for t in threads:
    t.setDaemon(True)
    t.start()

# Map the threads from their identifier to the thread object
threads_by_ident = dict((t.ident, t) for t in threads)

# Show where each thread is "blocked"
time.sleep(0.01)
with io_lock:
    for ident, frame in sys._current_frames().items():
        t = threads_by_ident.get(ident)
        if not t:
            # Main thread
            continue
        print('{} stopped in {} at line {} of {}'.format(
            t.name, frame.f_code.co_name,
            frame.f_lineno, frame.f_code.co_filename))

# 输出
Thread-1 with ident 5064 going to sleep
Thread-1 finishing
Thread-2 with ident 1372 going to sleep
Thread-3 with ident 7312 going to sleep
Thread-3 stopped in block at line 45 of L:/github/pymotw/pymotw-3/source/sys/sys_current_frames.py
Thread-2 stopped in block at line 46 of L:/github/pymotw/pymotw-3/source/sys/sys_current_frames.py
```

### 模块和import

#### 导入的模块
```python
import sys
import textwrap

names = sorted(sys.modules.keys())
name_text = ', '.join(names)

print(textwrap.fill(name_text, width=64))

# 输出
__main__, _bootlocale, _codecs, _codecs_cn, _collections,
_collections_abc, _frozen_importlib, _frozen_importlib_external,
_functools, _heapq, _imp, _io, _locale, _multibytecodec,
_operator, _signal, _sitebuiltins, _sre, _stat, _thread,
_warnings, _weakref, _weakrefset, abc, builtins, codecs,
collections, collections.abc, copyreg, encodings,
encodings.aliases, encodings.gbk, encodings.latin_1,
encodings.mbcs, encodings.utf_8, errno, functools, genericpath,
heapq, io, itertools, keyword, marshal, nt, ntpath, operator,
os, os.path, re, reprlib, site, sre_compile, sre_constants,
sre_parse, stat, sys, sysconfig, textwrap, types, weakref,
winreg, zipimport, zope
```

另外, 通过`sys.builtin_module_names`获取内建模块

#### 导入的路径
`sys.path`显示导入的路径
```python
import sys

for d in sys.path:
    print(d)

# 输出
L:\github\pymotw\pymotw-3\source\sys
D:\installed\Python35\lib\site-packages\pycharm-debug-py3k.egg
L:\github\pymotw\pymotw-3
D:\installed\Python35\python35.zip
D:\installed\Python35\DLLs
D:\installed\Python35\lib
D:\installed\Python35
D:\installed\Python35\lib\site-packages
```

导入路径可以通过`PYTHONPATH`环境变量修改, 应用也可以通过`sys.path.insert()`等方法直接修改

模块重载可以使用`imp.reload()`来实现


#### 运行时问题定位
类似于debug的功能

### os
os模块存放不同操作系统的特性. os模块的很多方法来源于Unix/Linux系统中的命令

`os.listdir()`显示目录下的文件
`os.walk()`返回目录下的(目录名称, 子目录,文件)三元组tuple

#### 管理文件系统的权限
`os.stat()`和`os.lstat()`返回文件或符号链接的权限
```python
import os
import sys
import time

if len(sys.argv) == 1:
    filename = __file__
else:
    filename = sys.argv[1]

stat_info = os.stat(filename)

print('os.stat({}):'.format(filename))
print('\tSize:', stat_info.st_size)
print('\tPermissions:', oct(stat_info.st_mode))
print('\tOwner:', stat_info.st_uid)
print('\tDevice:', stat_info.st_dev)
print('\tCreated      :', time.ctime(stat_info.st_ctime))
print('\tLast modified:', time.ctime(stat_info.st_mtime))
print('\tLast accessed:', time.ctime(stat_info.st_atime))

# 输出
os.stat(L:/github/pymotw/pymotw-3/source/os/os_stat.py):
	Size: 593
	Permissions: 0o100666
	Owner: 0
	Device: 2150490657
	Created      : Mon Sep 12 17:27:48 2016
	Last modified: Mon Sep  5 04:08:32 2016
	Last accessed: Mon Sep 12 17:27:48 2016
``` 

#### 创建和删除目录
`os.makedirs()`创建目录, `os.unlink()`删除文件, `os.rmdir()`删除目录

#### 符号链接
```python
import os

link_name = '/tmp/' + os.path.basename(__file__)

print('Creating link {} -> {}'.format(link_name, __file__))
os.symlink(__file__, link_name)

stat_info = os.lstat(link_name)
print('Permissions:', oct(stat_info.st_mode))

print('Points to:', os.readlink(link_name))

# Cleanup
os.unlink(link_name)
```

#### 安全的替换已存在的文件
`os.rename()`和`os.replace()`是原子操作, 可以用来安全的替换文件

#### 获取和修改应用所有者
`os.getuid()`,`os.getgid()`,`os.geteuid()`,`os.geteuid()`,`os.setuid()`,`os.setgid()`,`os.seteuid()`,`os.seteuid()`

#### 环境管理
`os.environ`和`os.getenv()`用于获取环境变量. `os.system()`用于执行命令

#### 管理工作路径
`os.getcwd()`和`os.chdir()`用于获取或修改当前工作路径

#### 子进程
`os.fork()`生成子进程, `os.getpid()`获取当前进程ID, `os.wait()`等待子进程结束,`os.waitpid()`等待指定的进程结束

`os.strerror()`获取进程错误码描述

### platform
探测平台的硬件, 操作系统和python解释器版本信息

#### 解释器
```python
import platform

print('Version      :', platform.python_version())
print('Version tuple:', platform.python_version_tuple())
print('Compiler     :', platform.python_compiler())
print('Build        :', platform.python_build())

# 输出
Version      : 3.5.1
Version tuple: ('3', '5', '1')
Compiler     : MSC v.1900 64 bit (AMD64)
Build        : ('v3.5.1:37a07cee5969', 'Dec  6 2015 01:54:25')
```

#### 平台
```python
import platform

print('Normal :', platform.platform())
print('Aliased:', platform.platform(aliased=True))
print('Terse  :', platform.platform(terse=True))

# 输出
Normal : Windows-7-6.1.7601-SP1
Aliased: Windows-7-6.1.7601-SP1
Terse  : Windows-7
```

#### 操作系统好硬件信息
![platform-info-functions](attachment/img/16/platform-info-functions.png) 

#### 执行架构
```python
import platform

print('interpreter:', platform.architecture())
print('/bin/ls    :', platform.architecture('/bin/ls'))
```

### resource
resource模块探测进程使用的系统资源, windows系统好像没有这个模块

#### 当前进程使用
`getrusage()`返回当前进程及其子进程的资源管理

#### 资源限制
`resource.getrlimit()`,`resource.setrlimit()`

### gc - 垃圾回收

#### 跟踪引用计数
`gc.get_referents()`和`gc.get_referrers()`获取被引用者(本身引用了谁)和引用者(谁引用了本身)信息

#### 强制垃圾回收
`gc.collect()`

#### 分带机制
python中的垃圾回收采用分带机制.总共有三个“代”，所谓的三"代”就是三个链表。当各个代中的对象数量达到一定数量时将触发Python的垃圾回收. 我们可以通过`gc.get_threshold()`和`gc.set_threshold()`来获取或设置每个带的对象大小

#### sysconfig
sysconfig模块提供了python配置信息的访问
