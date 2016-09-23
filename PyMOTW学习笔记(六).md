## 文件

### os.path - 平台独立的对文件名称的操作

#### 路径解析
平台独立的路径标识符
- os.sep: 路径分隔符,比如"/"
- os.extsep: 文件名和扩展名的分隔符, 比如"."
- os.pardir: 父路径, 比如".."
- os.curdir: 当前路径, 比如"."

`split()`会将路径分隔为两部分,并返回一个tuple. 
```python
import os.path

PATHS = [
    '/one/two/three',
    '/one/two/three/',
    '/',
    '.',
    '',
]

for path in PATHS:
    print('{!r:>17} : {}'.format(path, os.path.split(path)))

# 输出
 '/one/two/three' : ('/one/two', 'three')
'/one/two/three/' : ('/one/two/three', '')
              '/' : ('/', '')
              '.' : ('', '.')
               '' : ('', '')
```

`basename()`返回`split()`函数返回tuple的第二个值;`dirname()`返回`split()`函数返回tuple的第一个值

`splitext()`类似于`split()`函数, 但依据文件扩展名来分隔路径, 而不是目录来分割

`commonprefix()`返回路径列表中相同的前缀字符串, 而`commonpath()`返回路径列表中相同的路径
```python
import os.path

paths = ['/one/two/three/four',
         '/one/two/threefold',
         '/one/two/three/',
         ]
for path in paths:
    print('PATH:', path)

print()
print('PREFIX:', os.path.commonprefix(paths))

# 输出
PATH: /one/two/three/four
PATH: /one/two/threefold
PATH: /one/two/three/

PREFIX: /one/two/three
```

```python
import os.path

paths = ['/one/two/three/four',
         '/one/two/threefold',
         '/one/two/three/',
         ]
for path in paths:
    print('PATH:', path)

print()
print('PREFIX:', os.path.commonpath(paths))

# 输出
PATH: /one/two/three/four
PATH: /one/two/threefold
PATH: /one/two/three/

PREFIX: \one\two
```

#### 创建路径
`join()`用于路径连接并返回新的路径
`expandvars()`可用于展开(或解析)路径中的shell环境变量
```python
import os

os.environ['MYVAR'] = 'VALUE'
print(os.path.expandvars('/path/to/$MYVAR'))

# 输出
/path/to/VALUE
```

#### 正规化路径
`normpath()`用于对路径正规化
```python
import os.path

PATHS = [
    'one//two//three',
    'one/./two/./three',
    'one/../alt/two/three',
]

for path in PATHS:
    print('{!r:>22} : {!r}'.format(path, os.path.normpath(path)))

# 输出
     'one//two//three' : 'one/two/three'
   'one/./two/./three' : 'one/two/three'
'one/../alt/two/three' : 'alt/two/three'
```

`abspath()`用于将相对路径转换为绝对路径

#### 文件时间相关
```python
import os.path
import time

print('File         :', __file__)
print('Access time  :', time.ctime(os.path.getatime(__file__)))
print('Modified time:', time.ctime(os.path.getmtime(__file__)))
print('Change time  :', time.ctime(os.path.getctime(__file__)))
print('Size         :', os.path.getsize(__file__))

# 输出
File         : L:/github/pymotw/pymotw-3/source/os.path/ospath_properties.py
Access time  : Mon Sep 12 17:27:48 2016
Modified time: Mon Sep  5 04:08:32 2016
Change time  : Mon Sep 12 17:27:48 2016
Size         : 481
```

#### 测试文件
```python
import os.path

FILENAMES = [
    __file__,
    os.path.dirname(__file__),
    '/',
    './broken_link',
]

for file in FILENAMES:
    print('File        : {!r}'.format(file))
    print('Absolute    :', os.path.isabs(file))
    print('Is File?    :', os.path.isfile(file))
    print('Is Dir?     :', os.path.isdir(file))
    print('Is Link?    :', os.path.islink(file))
    print('Mountpoint? :', os.path.ismount(file))
    print('Exists?     :', os.path.exists(file))
    print('Link Exists?:', os.path.lexists(file))
    print()
```

### pathlib - 将文件系统路径作为对象

#### 创建路径
```python
import pathlib

usr = pathlib.PurePosixPath('/usr')
print(usr)

usr_local = usr / 'local'
print(usr_local)

usr_share = usr / pathlib.PurePosixPath('share')
print(usr_share)

root = usr / '..'
print(root)

etc = root / '/etc/'
print(etc)

# 输出
/usr
/usr/local
/usr/share
/usr/..
/etc
```

`resolve()`方法用来正规化路径(类似于`os.path.normpath()`),`joinpath()`方法用来连接路径(类似于`os.path.join()`) 
`with_name()`方法用于在同一路径下替换其他的文件, `with_suffix()`用于对同一文件替换不同的后缀名

#### 路径解析
`pathlib.Path`对象中, `parent`指的是父路径;`name`指的是文件名称; `suffix`指的是文件名后缀; `stem`指的是除去后缀名的文件名

#### 目录内容
`iterdir()`返回一个Path对象的generator
```python
import pathlib

p = pathlib.Path('.')

for f in p.iterdir():
    print(f)
```

`glob()`用于文件匹配
```python
import pathlib

p = pathlib.Path('..')

for f in p.glob('*.rst'):
    print(f)
```

` rglob()`支持`**`形式的递归查询

#### 文件读写
```python
import pathlib

f = pathlib.Path('example.txt')

f.write_bytes('This is the content'.encode('utf-8'))

with f.open('r', encoding='utf-8') as handle:
    print('read from open(): {!r}'.format(handle.read()))

print('read_text(): {!r}'.format(f.read_text('utf-8')))

# 输出
read from open(): 'This is the content'
read_text(): 'This is the content'
```

#### 目录操作和符号链接
`mkdir()`用来创建目录;`symlink_to()`用于创建符号链接

#### 文件类型

#### 文件属性
`stat()`或`lstat()`方法用于访问普通文件或符号链接文件属性. 

#### 权限操作
`chmod()`用于给文件赋予访问权限

#### 删除
`rmdir()`用于删除一个空的目录. 如果目录不存在或不为空, 则会抛出异常. `unlink()`用于删除文件和符号链接

### glob - 文件名模式匹配
glob模块不同于re模块, 其使用的是unix路径查询规则. 
- `*`: 匹配0个或多个字符
- `?`: 匹配单个字符
- `[]`: 范围匹配
- 不转义: 使用`glob.escape()`

### fnmatch - 处理unix系统的文件名比较
`fnmatch()`用于文件名和模式匹配. `fnmatchcase()`用于大小写匹配.` filter()`用于文件名模式匹配成功的过滤. `translate()`用于将glob模式转换为re模式

### linecache - 更有效的读取文本文件

### tempfile - 临时文件
临时文件会在用户临时目录下创建. 当使用with语句时, 会在with语句外自动调用close()方法来删除此文件
```python
import tempfile

print('TemporaryFile:')
with tempfile.TemporaryFile() as temp:
    print('temp:')
    print('  {!r}'.format(temp))
    print('temp.name:')
    print('  {!r}'.format(temp.name))

# 输出
TemporaryFile:
temp:
  <tempfile._TemporaryFileWrapper object at 0x0000000000DB4160>
temp.name:
  'C:\\Users\\LVCHEN~1\\AppData\\Local\\Temp\\tmph7_1zyth'
```

临时文件模式是以`w+b`的方式创建的, 也就是只可以读写二进制文件. 
```python
import tempfile

with tempfile.TemporaryFile() as temp:
    temp.write(b'Some data')

    temp.seek(0)
    print(temp.read())

# 输出
b'Some data'
```

但在创建临时文件时, 可指定文件模式为`w+t`, 这样就可读写文本文件了.
```python
import tempfile

with tempfile.TemporaryFile(mode='w+t') as temp:
    temp.write('Some data')

    temp.seek(0)
    print(temp.read())

# 输出
Some data
```

#### 有文件名的临时文件

#### spooled 临时文件
spooled临时文件会将临时文件内容先放入内存中,当内容大小超过阈值时再存入临时文件中. 
```python
import tempfile

with tempfile.SpooledTemporaryFile(max_size=100,
                                   mode='w+t',
                                   encoding='utf-8') as temp:
    print('temp: {!r}'.format(temp))

    for i in range(3):
        temp.write('This line is repeated over and over.\n')
        print(temp._rolled, temp._file)

# 输出
temp: <tempfile.SpooledTemporaryFile object at 0x0000000000B4B9E8>
False <_io.StringIO object at 0x0000000000DC8048>
False <_io.StringIO object at 0x0000000000DC8048>
True <tempfile._TemporaryFileWrapper object at 0x0000000000DC3080>
```

如果要明确临时文件内容从缓存写入磁盘中,可使用`rollover()`方法

#### 临时目录
使用`TemporaryDirectory`来创建临时目录
```python
import pathlib
import tempfile

with tempfile.TemporaryDirectory() as directory_name:
    the_dir = pathlib.Path(directory_name)
    print(the_dir)
    a_file = the_dir / 'a_file.txt'
    a_file.write_text('This file is deleted.')

print('Directory exists after?', the_dir.exists())
print('Contents after:', list(the_dir.glob('*')))

# 输出
C:\Users\LVCHEN~1\AppData\Local\Temp\tmpjhwlsmbr
Directory exists after? False
Contents after: []
```

#### 预测名称
临时文件也可通过一些参数来设定.貌似此功能在windows下不支持
```python
import tempfile

with tempfile.NamedTemporaryFile(suffix='_suffix',
                                 prefix='prefix_',
                                 dir='/tmp') as temp:
    print('temp:')
    print('  ', temp)
    print('temp.name:')
    print('  ', temp.name)

# 输出
temp:
   <tempfile._TemporaryFileWrapper object at 0x1018b2d68>
temp.name:
   /tmp/prefix_q6wd5czl_suffix
```

临时文件的默认路径, 前缀等可通过`tempfile.gettempdir()`,`tempfile.gettempprefix()`获取, 也可通过`tempfile.tempdir`来修改.
`tempfile.gettempdir()`搜索顺序为:
- 环境变量TMPDIR是否设置
- 环境变量TEMP是否设置
- 环境变量TMP是否设置
- 不同平台的fallback参数(windows一般为 C:\temp, C:\tmp, \temp, 或 \tmp,其他平台为/tmp,/var/tmp,/usr/tmp)
- 如果上述均没有设定, 则使用当前应用中`tempfile.tempdir`设定值

**感觉这个有问题, 下面的例子说明好像并非这样**

```python
import tempfile

tempfile.tempdir = '/I/changed/this/path'
print('gettempdir():', tempfile.gettempdir())

# 输出
gettempdir(): /I/changed/this/path
```

### shutil - 高阶的文件操作

#### 文件拷贝
使用`copyfile()`
```python
import glob
import shutil

print('BEFORE:', glob.glob('shutil_copyfile.*'))

shutil.copyfile('shutil_copyfile.py', 'shutil_copyfile.py.copy')

print('AFTER:', glob.glob('shutil_copyfile.*'))

# 输出
BEFORE: ['shutil_copyfile.py']
AFTER: ['shutil_copyfile.py', 'shutil_copyfile.py.copy']
```

`copyfile()`内部使用`copyfileobj()`函数

`copy()`函数类似于unix cp命令, 如果目标对象是个目录而不是文件, 新的文件就会被copy到此目录下
```python
import glob
import os
import shutil

os.mkdir('example')
print('BEFORE:', glob.glob('example/*'))

shutil.copy('shutil_copy.py', 'example')

print('AFTER :', glob.glob('example/*'))

# 输出
BEFORE: []
AFTER : ['example\\shutil_copy.py']
```

`copy2()`函数类似于`copy()`函数, 但还包括拷贝修改和访问时间
`copymode()`函数会拷贝源文件的访问权限到目标文件
`copystat()`函数会拷贝源文件的元信息到目标文件

#### 目录树操作
`copytree()`用于目录拷贝, 其会将源目录下的文件都拷贝到目标目录下, 此函数还可以有两个参数:
- copy_function: 目录内文件拷贝时调用
- ignore: 拷贝时忽略的子目录或文件模式

`rmtree()`用于删除目录及其内部文件, 其有两个参数
- ignore_errors: 当有异常发生时忽略
- onerror: 异常处理回调函数

`move()`用于移动文件或目录

#### 文件查询
`which()`函数用于在环境变量PATH中(或是在path参数中设定的以os.pathsep分隔的字符串)搜索匹配的文件, 如果没找到, 则返回None

#### 归档文件
`get_archive_formats()`函数返回当前操作系统支持的归档文件格式
```python
import shutil

for format, description in shutil.get_archive_formats():
    print('{:<5}: {}'.format(format, description))

# 输出
bztar: bzip2'ed tar-file
gztar: gzip'ed tar-file
tar  : uncompressed tar file
xztar: xz'ed tar-file
zip  : ZIP file
```

`make_archive()`函数用于打包文件

`get_unpack_formats()`函数用于获取系统支持的解压文件格式
```python
import shutil

for format, exts, description in shutil.get_unpack_formats():
    print('{:<5}: {}, names ending in {}'.format(
        format, description, exts))

# 输出
bztar: bzip2'ed tar-file, names ending in ['.tar.bz2', '.tbz2']
gztar: gzip'ed tar-file, names ending in ['.tar.gz', '.tgz']
tar  : uncompressed tar file, names ending in ['.tar']
xztar: xz'ed tar-file, names ending in ['.tar.xz', '.txz']
zip  : ZIP file, names ending in ['.zip']
```

#### 文件系统空间
`disk_usage()`用于返回当前磁盘的使用空间情况
```python
import shutil

total_b, used_b, free_b = shutil.disk_usage('.')

gib = 2 ** 30  # GiB == gibibyte
gb = 10 ** 9   # GB == gigabyte

print('Total: {:6.2f} GB  {:6.2f} GiB'.format(
    total_b / gb, total_b / gib))
print('Used : {:6.2f} GB  {:6.2f} GiB'.format(
    used_b / gb, used_b / gib))
print('Free : {:6.2f} GB  {:6.2f} GiB'.format(
    free_b / gb, free_b / gib))

# 输出
Total: 157.29 GB  146.48 GiB
Used :  22.87 GB   21.30 GiB
Free : 134.41 GB  125.18 GiB
```

### filecmp - 文件比较
`cmp()`用于比较文件系统中的两个文件. 如果要比较两个目录下的非递归文件, 可以使用`cmpfiles()`
`dircmp()`用于比较两个目录

### mmap - 内存映射文件
内存映射文件使用操作系统的虚拟内存来直接访问文件数据, 而不是通过普通的IO函数. 

#### 读
`mmap()`函数创建一个内存映射文件. 其第一个参数为`fileno()`或`file`对象或`os.open()`返回的文件描述符; 第二个参数为映射大小, 如果为0, 表示整个文件映射. 如果映射大小大于文件大小, 则文件会被扩展至整个映射区大小. windows系统中不支持创建一个0长度的映射区. 
```python
import mmap

with open('lorem.txt', 'r') as f:
    with mmap.mmap(f.fileno(), 0,
                   access=mmap.ACCESS_READ) as m:
        print('First 10 bytes via read :', m.read(10))
        print('First 10 bytes via slice:', m[:10])
        print('2nd   10 bytes via read :', m.read(10))

# 输出
First 10 bytes via read : b'Lorem ipsu'
First 10 bytes via slice: b'Lorem ipsu'
2nd   10 bytes via read : b'm dolor si'
```

#### 写

### codecs - 字符串编解码
python3.x版本中区分了"text"和"byte"字符串. bytes对象使用8位字节值. 而str字符串则使用2~4个字节的unicode编码. 

