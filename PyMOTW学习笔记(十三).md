## 应用构建

### argparse - 命令行参数解析
argparse模块在python2.7版本中被加入进行用于替代optparse模块. 

```python
import argparse

parser = argparse.ArgumentParser(description='Short sample app')

parser.add_argument('-a', action="store_true", default=False)
parser.add_argument('-b', action="store", dest="b")
parser.add_argument('-c', action="store", dest="c", type=int)

print(parser.parse_args(['-a', '-bval', '-c', '3']))

# 输出
Namespace(a=True, b='val', c=3)
```

argparse的参数动作有如下几种:
- store: 存储. 默认. 有个可选的type表示转换为哪种类型
- store_const: 存储为预先设定的值
- store_true/store_false: 存储为Boolean值
- append: 存储到list中. 如果`add_argument()`对同一个目标多次调用, 则多个值存放到一起
- append_const: 存储预先设定的值到list
- version: 打印版本信息并退出

```python
import argparse

parser = argparse.ArgumentParser()

parser.add_argument('-s', action='store',
                    dest='simple_value',
                    help='Store a simple value')

parser.add_argument('-c', action='store_const',
                    dest='constant_value',
                    const='value-to-store',
                    help='Store a constant value')

parser.add_argument('-t', action='store_true',
                    default=False,
                    dest='boolean_switch',
                    help='Set a switch to true')
parser.add_argument('-f', action='store_false',
                    default=False,
                    dest='boolean_switch',
                    help='Set a switch to false')

parser.add_argument('-a', action='append',
                    dest='collection',
                    default=[],
                    help='Add repeated values to a list')

parser.add_argument('-A', action='append_const',
                    dest='const_collection',
                    const='value-1-to-append',
                    default=[],
                    help='Add different values to list')
parser.add_argument('-B', action='append_const',
                    dest='const_collection',
                    const='value-2-to-append',
                    help='Add different values to list')

parser.add_argument('--version', action='version',
                    version='%(prog)s 1.0')

results = parser.parse_args()
print('simple_value     = {!r}'.format(results.simple_value))
print('constant_value   = {!r}'.format(results.constant_value))
print('boolean_switch   = {!r}'.format(results.boolean_switch))
print('collection       = {!r}'.format(results.collection))
print('const_collection = {!r}'.format(results.const_collection))

# 输出
$ python3 argparse_action.py -h

usage: argparse_action.py [-h] [-s SIMPLE_VALUE] [-c] [-t] [-f]
                          [-a COLLECTION] [-A] [-B] [--version]

optional arguments:
  -h, --help       show this help message and exit
  -s SIMPLE_VALUE  Store a simple value
  -c               Store a constant value
  -t               Set a switch to true
  -f               Set a switch to false
  -a COLLECTION    Add repeated values to a list
  -A               Add different values to list
  -B               Add different values to list
  --version        show program's version number and exit

$ python3 argparse_action.py -s value

simple_value     = 'value'
constant_value   = None
boolean_switch   = False
collection       = []
const_collection = []

$ python3 argparse_action.py -c

simple_value     = None
constant_value   = 'value-to-store'
boolean_switch   = False
collection       = []
const_collection = []

$ python3 argparse_action.py -t

simple_value     = None
constant_value   = None
boolean_switch   = True
collection       = []
const_collection = []

$ python3 argparse_action.py -f

simple_value     = None
constant_value   = None
boolean_switch   = False
collection       = []
const_collection = []

$ python3 argparse_action.py -a one -a two -a three

simple_value     = None
constant_value   = None
boolean_switch   = False
collection       = ['one', 'two', 'three']
const_collection = []

$ python3 argparse_action.py -B -A

simple_value     = None
constant_value   = None
boolean_switch   = False
collection       = []
const_collection = ['value-2-to-append', 'value-1-to-append']

$ python3 argparse_action.py --version

argparse_action.py 1.0
```

#### 选项前缀
`argparse.ArgumentParser()`支持一个参数`prefix_chars`,用于设定参数的前缀

#### 参数来源
除了通过`parser.add_argument()`这种方式从命令行中解析参数外, 还可以通过`parser.parse_args()`从字符串中解析参数

#### help
默认情况下,`argparse.ArgumentParser()`的`add_help`参数为True, 表示可以通过`-h`显示参数输入帮助. 我们也可以将此值设置为False,表示不支持`-h`

`argparse.ArgumentParser()`还有个kv参数`formatter_class`,用于设置格式化输出. 比如当设置为`argparse.RawTextHelpFormatter`表示以预先格式化的方式输出

#### parser组织
argparse还支持类似继承的情况. 比如:
```python
# argparse_parent_base.py
import argparse

parser = argparse.ArgumentParser(add_help=False)

parser.add_argument('--user', action="store")
parser.add_argument('--password', action="store")

# argparse_uses_parent.py
import argparse
import argparse_parent_base

parser = argparse.ArgumentParser(
    parents=[argparse_parent_base.parser],
)

parser.add_argument('--local-arg',
                    action="store_true",
                    default=False)

print(parser.parse_args())
```

#### 选项冲突
`argparse.ArgumentParser()`有个参数`conflict_handler`,可设置为:
- error: 默认, 选项冲突报异常
- resolve: 依据添加顺序,用后者覆盖前者
```python
import argparse

parser = argparse.ArgumentParser(conflict_handler='resolve')

parser.add_argument('-a', action="store")
parser.add_argument('-b', action="store", help='Short alone')
parser.add_argument('--long-b', '-b',
                    action="store",
                    help='Long and short together')

print(parser.parse_args(['-h']))

# 输出
usage: argparse_conflict_handler_resolve.py [-h] [-a A] [--long-b LONG_B]

optional arguments:
  -h, --help            show this help message and exit
  -a A
  --long-b LONG_B, -b LONG_B
                        Long and short together
```

#### 参数分组
默认情况下, argparse支持两个参数分组:
- 可选的选项参数
- 必输的位置参数

```python
import argparse

parser = argparse.ArgumentParser(description='Short sample app')

parser.add_argument('--optional', action="store_true",
                    default=False)
parser.add_argument('positional', action="store")

print(parser.parse_args())

# 输出
$ python3 argparse_default_grouping.py -h

usage: argparse_default_grouping.py [-h] [--optional] positional

Short sample app

positional arguments:
  positional

optional arguments:
  -h, --help  show this help message and exit
  --optional
```

但我们可以自定义参数分组:
```python
# argparse_parent_with_group.py
import argparse

parser = argparse.ArgumentParser(add_help=False)

group = parser.add_argument_group('authentication')

group.add_argument('--user', action="store")
group.add_argument('--password', action="store")

# argparse_uses_parent_with_group.py
import argparse
import argparse_parent_with_group

parser = argparse.ArgumentParser(
    parents=[argparse_parent_with_group.parser],
)

parser.add_argument('--local-arg',
                    action="store_true",
                    default=False)

print(parser.parse_args())
```

#### 参数互斥
可以通过创建一个互斥组来使组中的参数互斥
```python
import argparse

parser = argparse.ArgumentParser()

group = parser.add_mutually_exclusive_group()
group.add_argument('-a', action='store_true')
group.add_argument('-b', action='store_true')

print(parser.parse_args())
```

#### 嵌套解析
有时候, 我们会遇到嵌套参数需要解析的情况.
```python
import argparse

parser = argparse.ArgumentParser()

subparsers = parser.add_subparsers(help='commands')

# A list command
list_parser = subparsers.add_parser(
    'list', help='List contents')
list_parser.add_argument(
    'dirname', action='store',
    help='Directory to list')

# A create command
create_parser = subparsers.add_parser(
    'create', help='Create a directory')
create_parser.add_argument(
    'dirname', action='store',
    help='New directory to create')
create_parser.add_argument(
    '--read-only', default=False, action='store_true',
    help='Set permissions to prevent writing to the directory',
)

# A delete command
delete_parser = subparsers.add_parser(
    'delete', help='Remove a directory')
delete_parser.add_argument(
    'dirname', action='store', help='The directory to remove')
delete_parser.add_argument(
    '--recursive', '-r', default=False, action='store_true',
    help='Remove the contents of the directory, too',
)

print(parser.parse_args())

# 输出
$ python3 argparse_subparsers.py -h

usage: argparse_subparsers.py [-h] {list,create,delete} ...

positional arguments:
  {list,create,delete}  commands
    list                List contents
    create              Create a directory
    delete              Remove a directory

optional arguments:
  -h, --help            show this help message and exit

$ python3 argparse_subparsers.py create -h

usage: argparse_subparsers.py create [-h] [--read-only] dirname

positional arguments:
  dirname      New directory to create

optional arguments:
  -h, --help   show this help message and exit
  --read-only  Set permissions to prevent writing to the directo
ry
```

#### 可变长度的参数列表
argparse的参数还支持可变长度的参数

![variable-argument-flags](attachment/img/13/variable-argument-flags.png)

```python
import argparse

parser = argparse.ArgumentParser()

parser.add_argument('--three', nargs=3)
parser.add_argument('--optional', nargs='?')
parser.add_argument('--all', nargs='*', dest='all')
parser.add_argument('--one-or-more', nargs='+')

print(parser.parse_args())
``` 

#### 参数类型
```python
import argparse

parser = argparse.ArgumentParser()

parser.add_argument('-i', type=int)
parser.add_argument('-f', type=float)
parser.add_argument('--file', type=open)

try:
    print(parser.parse_args())
except IOError as msg:
    parser.error(str(msg))
```

#### 限制参数的输入值
```python
import argparse

parser = argparse.ArgumentParser()

parser.add_argument(
    '--mode',
    choices=('read-only', 'read-write'),
)

print(parser.parse_args())
```

#### 文件参数
```python
import argparse

parser = argparse.ArgumentParser()

parser.add_argument('-i', metavar='in-file',
                    type=argparse.FileType('rt'))
parser.add_argument('-o', metavar='out-file',
                    type=argparse.FileType('wt'))

try:
    results = parser.parse_args()
    print('Input file:', results.i)
    print('Output file:', results.o)
except IOError as msg:
    parser.error(str(msg))
```

### getopt - 命令行选项解析
getopt模块虽然没有被废弃, 但argparse模块则更强大

### readline 
用于GNU readline的自动补全等功能

### getpass
```python
import getpass

try:
    p = getpass.getpass()
except Exception as err:
    print('ERROR:', err)
else:
    print('You entered:', p)
```
其kv参数包括: 
- `prompt`: 用于密码输入的提示显示
- `stream`: 默认为`sys.stdout`,可修改为其他输出流

### cmd
cmd模块可以和readline模块相结合, 用于和shell打交道

### shlex - 解析shell格式的语法
有些字符串可能不在一行表示, 或包含一些特殊符号等等. 则可以使用shlex模块来解析

### configparser
configparser模块用来解析类似于ini的文件. 

#### 解析文件格式
configparser解析的配置文件格式为:
- 以[]框起来的内容:　这部分为section
- section中包含若干个option.每个option在一行中表示. 
- option由两部分组成: name和value, 以冒号(:)或等号(=)分隔. value可跨多行
- 以分号(;)和井号(#)开头的表示为注释

举例如下:
```python
# This is a simple example with comments.
[bug_tracker]
url = http://localhost:8080/bugs/
username = dhellmann
; You should not store passwords in plain text
; configuration files.
password = SECRET
```

#### 读
```python
from configparser import ConfigParser

parser = ConfigParser()
parser.read('simple.ini')

print(parser.get('bug_tracker', 'url'))
```

`read()`方法也支持对多个文件的读取.
```python
from configparser import ConfigParser
import glob

parser = ConfigParser()

candidates = ['does_not_exist.ini', 'also-does-not-exist.ini',
              'simple.ini', 'multisection.ini',
              ]

found = parser.read(candidates)

missing = set(candidates) - set(found)

print('Found config files:', sorted(found))
print('Missing files     :', sorted(missing))

# 输出
Found config files: ['multisection.ini', 'simple.ini']
Missing files     : ['also-does-not-exist.ini', 'does_not_exist.ini']
```

#### 访问配置文件各个结构
```python
from configparser import ConfigParser

parser = ConfigParser()
parser.read('multisection.ini')

for section_name in parser.sections():
    print('Section:', section_name)
    print('  Options:', parser.options(section_name))
    for name, value in parser.items(section_name):
        print('  {} = {}'.format(name, value))
    print()

```
从上例中可以看出, `sections()`和`options()`返回的是list,而`items()`返回的是tuple. ConfigParser同时也支持dict的数据结构
```python
from configparser import ConfigParser

parser = ConfigParser()
parser.read('multisection.ini')

for section_name in parser:
    print('Section:', section_name)
    section = parser[section_name]
    print('  Options:', list(section.keys()))
    for name in section:
        print('  {} = {}'.format(name, section[name]))
    print()
```

要判断某个section是否存在, 可使用`has_section()`;`has_option()`可判断某个option是否在section中

#### 值类型
ConfigParser提供了诸如`getInt()`,`getfloat()`等方法来返回转换后的值类型
```python
from configparser import ConfigParser

parser = ConfigParser()
parser.read('types.ini')

print('Integers:')
for name in parser.options('ints'):
    string_value = parser.get('ints', name)
    value = parser.getint('ints', name)
    print('  {:<12} : {!r:<7} -> {}'.format(
        name, string_value, value))

print('\nFloats:')
for name in parser.options('floats'):
    string_value = parser.get('floats', name)
    value = parser.getfloat('floats', name)
    print('  {:<12} : {!r:<7} -> {:0.2f}'.format(
        name, string_value, value))

print('\nBooleans:')
for name in parser.options('booleans'):
    string_value = parser.get('booleans', name)
    value = parser.getboolean('booleans', name)     # 0为False, 非0为True
    print('  {:<12} : {!r:<7} -> {}'.format(
        name, string_value, value))
```

ConfigParser还支持自定义的类型转换
```python
from configparser import ConfigParser
import datetime


def parse_iso_datetime(s):
    print('parse_iso_datetime({!r})'.format(s))
    return datetime.datetime.strptime(s, '%Y-%m-%dT%H:%M:%S.%f')


parser = ConfigParser(
    converters={
        'datetime': parse_iso_datetime,
    }
)
parser.read('custom_types.ini')

string_value = parser['datetimes']['due_date']
value = parser.getdatetime('datetimes', 'due_date')
print('due_date : {!r} -> {!r}'.format(string_value, value))

# 输出
parse_iso_datetime('2015-11-08T11:30:05.905898')
due_date : '2015-11-08T11:30:05.905898' -> datetime.datetime(2015, 11, 8, 11, 30, 5, 905898)
```

ConfigParser还支持一个option只有name, 没有value. 这种情况下此option可作为一个判断标志
```python
import configparser

# Require values
try:
    parser = configparser.ConfigParser()
    parser.read('allow_no_value.ini')
except configparser.ParsingError as err:
    print('Could not parse:', err)

# Allow stand-alone option names
print('\nTrying again with allow_no_value=True')
parser = configparser.ConfigParser(allow_no_value=True)
parser.read('allow_no_value.ini')
for flag in ['turn_feature_on', 'turn_other_feature_on']:
    print('\n', flag)
    exists = parser.has_option('flags', flag)
    print('  has_option:', exists)
    if exists:
        print('         get:', parser.get('flags', flag))

# 输出
Could not parse: Source contains parsing errors: 'allow_no_value.ini'
	[line  2]: 'turn_feature_on\n'

Trying again with allow_no_value=True

 turn_feature_on
  has_option: True
         get: None

 turn_other_feature_on
  has_option: False
```

#### 修改
ConfigParser可通过`add_section()`和`set()`方法来进行写操作
```python
import configparser

parser = configparser.SafeConfigParser()

parser.add_section('bug_tracker')
parser.set('bug_tracker', 'url', 'http://localhost:8080/bugs')
parser.set('bug_tracker', 'username', 'dhellmann')
parser.set('bug_tracker', 'password', 'secret')

for section in parser.sections():
    print(section)
    for name, value in parser.items(section):
        print('  {} = {!r}'.format(name, value))

# 输出
bug_tracker
  url = 'http://localhost:8080/bugs'
  username = 'dhellmann'
  password = 'secret'
```

`remove_section()`和`remove_option()`可实现删除操作

#### 保存配置文件
ConfigParser的`write()`方法可实现写入操作, 但注释不会被写入
```python
import configparser
import sys

parser = configparser.ConfigParser()

parser.add_section('bug_tracker')
parser.set('bug_tracker', 'url', 'http://localhost:8080/bugs')
parser.set('bug_tracker', 'username', 'dhellmann')
parser.set('bug_tracker', 'password', 'secret')

parser.write(sys.stdout)

# 输出
[bug_tracker]
url = http://localhost:8080/bugs
username = dhellmann
password = secret
```

#### option的搜索路径
ConfigParser使用的是多层搜索方式. 当搜索一个option时, 先判断其对应的section是否存在.如果不存在, 判断`DEFAULT` section是否存在,如有也不存在, 则抛出NoSectionError

#### value参数化
option的value可进行参数化配置, 比如如下的配置文件
```ini
[bug_tracker]
protocol = http
server = localhost
port = 8080
url = %(protocol)s://%(server)s:%(port)s/bugs/
username = dhellmann
password = SECRET
```

```python
from configparser import ConfigParser

parser = ConfigParser()
parser.read('interpolation.ini')

print('Original value       :', parser.get('bug_tracker', 'url'))

parser.set('bug_tracker', 'port', '9090')
print('Altered port value   :', parser.get('bug_tracker', 'url'))

print('Without interpolation:', parser.get('bug_tracker', 'url',
                                           raw=True))

# 输出
Original value       : http://localhost:8080/bugs/
Altered port value   : http://localhost:9090/bugs/
Without interpolation: %(protocol)s://%(server)s:%(port)s/bugs/
```

#### 逃逸字符
从上面的例子中可以看出, %可用于value参数化, 因此要让此字符逃逸, 可使用%%

#### 扩展和取消参数化标识符
默认情况下, 参数化标识符为%, 我们可使用
```python
parser = ConfigParser(interpolation=ExtendedInterpolation())
```
来扩展,让其支持`${}`标识符. 同时, 我们可以使用
```python
parser = ConfigParser(interpolation=None)
```
让其不支持value参数化

### logging 
logging模块包括4个组件:
- Logger: 用于日志记录
- LogRecord: 存放日志信息
- Handler: 配置如何接受LogRecord数据
- Formatter: 日志输出的格式化

#### log到文件
```python
import logging

LOG_FILENAME = 'logging_example.out'
logging.basicConfig(
    filename=LOG_FILENAME,
    level=logging.DEBUG,
)

logging.debug('This message should go to the log file')

with open(LOG_FILENAME, 'rt') as f:
    body = f.read()

print('FILE:')
print(body)

# 输出
FILE:
DEBUG:root:This message should go to the log file
```

#### rotate日志文件
```python
import glob
import logging
import logging.handlers

LOG_FILENAME = 'logging_rotatingfile_example.out'

# Set up a specific logger with our desired output level
my_logger = logging.getLogger('MyLogger')
my_logger.setLevel(logging.DEBUG)

# Add the log message handler to the logger
handler = logging.handlers.RotatingFileHandler(
    LOG_FILENAME,
    maxBytes=20,
    backupCount=5,
)
my_logger.addHandler(handler)

# Log some messages
for i in range(20):
    my_logger.debug('i = %d' % i)

# See what files are created
logfiles = glob.glob('%s*' % LOG_FILENAME)
for filename in logfiles:
    print(filename)

# 输出
logging_rotatingfile_example.out
logging_rotatingfile_example.out.1
logging_rotatingfile_example.out.2
logging_rotatingfile_example.out.3
logging_rotatingfile_example.out.4
logging_rotatingfile_example.out.5
```

#### 日志级别
![logging-level](attachment/img/13/logging-level.png) 

#### log tree
log实例对应的包和模块等等类似于java中的Log4j或Slf4j, 可以让不同包或模块下的logger对象拥有不同的级别, 处理器等等

### fileinput 
fileinput模块可以对一个或多个文件中的内容进行迭代、遍历等操作。该模块的input()函数有点类似文件readlines()方法，区别在于前者是一个迭代对象，需要用for循环迭代，后者是一次性读取所有行。 用fileinput 对文件进行循环遍历，格式化输出，查找、替换等操作，非常方便。 
常用函数有:
- fileinput.input(): 返回能够用于for循环遍历的对象
- fileinput.filename(): 返回当前文件的名称
- fileinput.lineno(): 返回当前已经读取的行的数量（或者序号）
- fileinput.filelineno(): 返回当前读取的行的行号
- fileinput.isfirstline(): 检查当前行是否是文件的第一行
- fileinput.isstdin(): 判断最后一行是否从stdin中读取
- fileinput.close(): 关闭队列

### atexit - 应用关闭时的回调
类似于java中的`Runtime.getRuntime().addShutdownHook()`方法

```python
import atexit

def all_done():
    print('all_done()')

print('Registering')
atexit.register(all_done)
print('Registered')

# 输出
Registering
Registered
all_done()
```

`atexit`还可以注册多个函数, 应用退出后, 函数的调用顺序为注册顺序的反序
```python
import atexit


def my_cleanup(name):
    print('my_cleanup({})'.format(name))

atexit.register(my_cleanup, 'first')
atexit.register(my_cleanup, 'second')
atexit.register(my_cleanup, 'third')

# 输出
my_cleanup(third)
my_cleanup(second)
my_cleanup(first)
```

还可以使用函数装饰器的方式来注册
```python
import atexit

@atexit.register
def all_done():
    print('all_done()')

print('starting main program')
```

取消注册科使用`unregister()`

#### 哪些情况下atexit注册函数不会被调用
下述情况不会被调用
- signal导致应用被停掉
- 直接调用`os._exit()`
- python解释器探测到fatal错误

#### 异常处理
atxit模块抛出的异常会被打印到控制台上, 并且最后一个抛出的异常会被作为程序异常被重新抛出

### sched - 定时器
sched提供了两种方式用于定时:
- `enter()`: 过多长时间触发
- `entertabs()`: 在具体的时间点触发


```python
import sched
import time

scheduler = sched.scheduler(time.time, time.sleep)


def print_event(name, start):
    now = time.time()
    elapsed = int(now - start)
    print('EVENT: {} elapsed={} name={}'.format(
        time.ctime(now), elapsed, name))

start = time.time()
print('START:', time.ctime(start))
scheduler.enter(2, 1, print_event, ('first', start))
scheduler.enter(3, 1, print_event, ('second', start))

scheduler.run()

# 输出
START: Thu Sep 22 11:24:57 2016
EVENT: Thu Sep 22 11:24:59 2016 elapsed=2 name=first
EVENT: Thu Sep 22 11:25:00 2016 elapsed=3 name=second
```

#### Event重叠
如果任务执行时间大于delay时间, 就会出现事件重叠的情况. sched采取推迟执行的方式, 不会漏掉每一个Event
```python
import sched
import time

scheduler = sched.scheduler(time.time, time.sleep)


def long_event(name):
    print('BEGIN EVENT :', time.ctime(time.time()), name)
    time.sleep(2)
    print('FINISH EVENT:', time.ctime(time.time()), name)

print('START:', time.ctime(time.time()))
scheduler.enter(2, 1, long_event, ('first',))
scheduler.enter(3, 1, long_event, ('second',))

scheduler.run()

# 输出
START: Thu Sep 22 11:28:32 2016
BEGIN EVENT : Thu Sep 22 11:28:34 2016 first
FINISH EVENT: Thu Sep 22 11:28:34 2016 first
BEGIN EVENT : Thu Sep 22 11:28:35 2016 second
FINISH EVENT: Thu Sep 22 11:28:35 2016 second
```

#### 优先级
同一时间如果有多个Event来到, 则依据优先级触发
```python
import sched
import time

scheduler = sched.scheduler(time.time, time.sleep)


def print_event(name):
    print('EVENT:', time.ctime(time.time()), name)

now = time.time()
print('START:', time.ctime(now))
scheduler.enterabs(now + 2, 2, print_event, ('first',))     # 优先级为2
scheduler.enterabs(now + 2, 1, print_event, ('second',))    # 优先级为1,高于优先级2

scheduler.run()

# 输出
START: Thu Sep 22 11:31:26 2016
EVENT: Thu Sep 22 11:31:28 2016 second
EVENT: Thu Sep 22 11:31:28 2016 first
```

#### Event取消
`enter()`和`entertabs`返回的Event引用可以通过`scheduler.cancel()`取消
```python
import sched
import threading
import time

scheduler = sched.scheduler(time.time, time.sleep)

# Set up a global to be modified by the threads
counter = 0


def increment_counter(name):
    global counter
    print('EVENT:', time.ctime(time.time()), name)
    counter += 1
    print('NOW:', counter)

print('START:', time.ctime(time.time()))
e1 = scheduler.enter(2, 1, increment_counter, ('E1',))
e2 = scheduler.enter(3, 1, increment_counter, ('E2',))

# Start a thread to run the events
t = threading.Thread(target=scheduler.run)
t.start()

# Back in the main thread, cancel the first scheduled event.
scheduler.cancel(e1)

# Wait for the scheduler to finish running in the thread
t.join()

print('FINAL:', counter)

# 输出
START: Thu Sep 22 11:37:35 2016
EVENT: Thu Sep 22 11:37:38 2016 E2
NOW: 1
FINAL: 1
```