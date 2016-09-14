## string

在python3中, string模块的很多方法都加入到str对象了. 

- capwords: 句子中单词首字母大写. 

### Templates
```python
import string

values = {'var': 'foo'}

t = string.Template("""
Variable        : $var
Escape          : $$
Variable in text: ${var}iable
""")

print('TEMPLATE:', t.substitute(values))

s = """
Variable        : %(var)s
Escape          : %%
Variable in text: %(var)siable
"""

print('INTERPOLATION:', s % values)
```

如果key不存在, 调用`substitute()`方法会抛出KeyError异常, 这可以通过`safe_substitute()`避免异常的抛出. 

`string.Template`是个对象, 还可以被用来继承, 修改其默认的配置
```python
class MyTemplate(string.Template):
    delimiter = '%'         # 使用%替换$作为变量符
    idpattern = '[a-z]+_[a-z]+'     # 替换模式
```

### 常量
string模块包含了一些常量,可用于我们的判断
```python
ascii_letters='abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'
ascii_lowercase='abcdefghijklmnopqrstuvwxyz'
ascii_uppercase='ABCDEFGHIJKLMNOPQRSTUVWXYZ'
digits='0123456789'
hexdigits='0123456789abcdefABCDEF'
octdigits='01234567'
printable='0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ!"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~ \t\n\r\x0b\x0c'
punctuation='!"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~'
whitespace=' \t\n\r\x0b\x0c'
```

## textwrap -格式化文本段
- `textwrap.fill()`: 格式化文本段输出. 文本左对齐, 但第一行会保留indent
- `textwrap.dedent()`: indent的相反


## re - 正则表达式
python中的正则是基于Perl正则, 但有些许增强

### 在文本中查找模式
`re.search()`方法会返回一个match对象. 当match对象不为空时, 其包含原始的字符串, 使用的正则, 匹配的位置信息等等.
```python
import re

pattern = 'this'
text = 'Does this text match the pattern?'

match = re.search(pattern, text)

s = match.start()
e = match.end()

print('Found "{}"\nin "{}"\nfrom {} to {} ("{}")'.format(
    match.re.pattern, match.string, s, e, text[s:e]))
```

### 正则编译
更常用的方式是将正则表达式编译成regex对象使用
```python
import re

# Precompile the patterns
regexes = [
    re.compile(p)
    for p in ['this', 'that']
]
text = 'Does this text match the pattern?'

print('Text: {!r}\n'.format(text))

for regex in regexes:
    print('Seeking "{}" ->'.format(regex.pattern),
          end=' ')

    if regex.search(text):
        print('match!')
    else:
        print('no match')
```

### 多重匹配
`re.search()`返回的是单个匹配对象, 而`re.findall()`可一次返回多个匹配对象. `re.finditer()`返回匹配对象迭代器

### 正则语法
#### 重复
- `*`: 0次或多次
- `+`: 一次或多次
- `?`: 0次或一次
- `{n}`: n次
- `{n,m}`: n到m次

python正则在匹配时, 默认使用贪婪(greedy)模式来匹配,即最大长度匹配. 可通过在匹配模式后加`?`使之关闭

#### 字符集
字符集是字符的分组, 通过`[]`来表示. 在`[]`中,`^`表示不存在某个字符

#### 转移码
![escape codes](attachment/img/1/escape-codes.png) 

#### 锚点
![anchor codes](attachment/img/1/anchor-codes.png) 

#### re.match
如果字符串正则匹配从第一个字符开始, 则可使用`re.match()`来替换`re.search()`

#### 分组
分组采用`()`来表示

### 查询选项

#### 忽略大小写
```python
import re
with_case = re.compile(pattern)
without_case = re.compile(pattern, re.IGNORECASE)
```

#### 多行输入
```python
import re

single_line = re.compile(pattern)
multiline = re.compile(pattern, re.MULTILINE)
```

#### unicode还是ascii
```python
import re

ascii_pattern = re.compile(pattern, re.ASCII)
unicode_pattern = re.compile(pattern)
```

### 正则标志缩写
除了上述的选项外, 我们还可以通过正则标示缩写来实现相同的功能
![regex-flag-abbreviation](attachment/img/1/regex-flag-abbreviation.png) 

## difflib - 序列对象比较
这个模块类似于某些版本管理中的文件比较功能. 