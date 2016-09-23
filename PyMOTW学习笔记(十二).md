## Internet

### base64 - 二进制数据到ASCII的编解码
`base64.b64encode()`将二进制数据编码为ASCII字符串, `base64.b64decode()`将ASCII字符串解码为二进制数据

### webbrowser - 显示web网页
`webbrowser.open()`在浏览器中打开一个新的tab页面, `webbrowser.open_new()`打开一个新的浏览器显示
`webbrowser.get()`返回一个指定的浏览器

### uuid

#### uuid1 - 依据mac地址生成
```python
import uuid

u = uuid.uuid1()

print(u)
print(type(u))
print('bytes   :', repr(u.bytes))
print('hex     :', u.hex)
print('int     :', u.int)
print('urn     :', u.urn)
print('variant :', u.variant)
print('version :', u.version)
print('fields  :', u.fields)
print('\ttime_low            : ', u.time_low)
print('\ttime_mid            : ', u.time_mid)
print('\ttime_hi_version     : ', u.time_hi_version)
print('\tclock_seq_hi_variant: ', u.clock_seq_hi_variant)
print('\tclock_seq_low       : ', u.clock_seq_low)
print('\tnode                : ', u.node)
print('\ttime                : ', u.time)
print('\tclock_seq           : ', u.clock_seq)

# 输出
c8b25a1e-7fa7-11e6-8609-d8cb8ad90449
<class 'uuid.UUID'>
bytes   : b'\xc8\xb2Z\x1e\x7f\xa7\x11\xe6\x86\t\xd8\xcb\x8a\xd9\x04I'
hex     : c8b25a1e7fa711e68609d8cb8ad90449
int     : 266771655831018149368734425243585152073
urn     : urn:uuid:c8b25a1e-7fa7-11e6-8609-d8cb8ad90449
variant : specified in RFC 4122
version : 1
fields  : (3367131678, 32679, 4582, 134, 9, 238368719438921)
	time_low            :  3367131678
	time_mid            :  32679
	time_hi_version     :  4582
	clock_seq_hi_variant:  134
	clock_seq_low       :  9
	node                :  238368719438921
	time                :  136937197284776478
	clock_seq           :  1545
```

#### uuid3和uuid5 

#### uuid4
依据随机数生成

### json
json模块提供的api类似于pickle模块

#### 编解码解绑数据类型
```python
import json

data = [{'a': 'A', 'b': (2, 4), 'c': 3.0}]
print('DATA:', repr(data))

data_string = json.dumps(data)
print('JSON:', data_string)

# 输出
DATA: [{'c': 3.0, 'b': (2, 4), 'a': 'A'}]
JSON: [{"c": 3.0, "b": [2, 4], "a": "A"}]
```

json编码后的数据解码可能会和元素数据不一致
```python
import json

data = [{'a': 'A', 'b': (2, 4), 'c': 3.0}]
print('DATA   :', data)

data_string = json.dumps(data)
print('ENCODED:', data_string)

decoded = json.loads(data_string)
print('DECODED:', decoded)

print('ORIGINAL:', type(data[0]['b']))
print('DECODED :', type(decoded[0]['b']))

# 输出
DATA   : [{'a': 'A', 'b': (2, 4), 'c': 3.0}]
ENCODED: [{"a": "A", "b": [2, 4], "c": 3.0}]
DECODED: [{'a': 'A', 'b': [2, 4], 'c': 3.0}]
ORIGINAL: <class 'tuple'>
DECODED : <class 'list'>
```

#### 格式化输出还是紧凑输出
`json.dumps()`支持一些kv参数:
- sort_keys: 是否排序
- indent: 格式化

#### 对dictionary的格式化
json模块要求元素数据中的key为str类型, 否则会抛出TypeError异常. 则可以通过`skipkeys`kv参数来忽略不能格式化的key
```python
import json

data = [{'a': 'A', 'b': (2, 4), 'c': 3.0, ('d',): 'D tuple'}]

print('First attempt')
try:
    print(json.dumps(data))
except TypeError as err:
    print('ERROR:', err)

print()
print('Second attempt')
print(json.dumps(data, skipkeys=True))

# 输出
First attempt
ERROR: keys must be a string

Second attempt
[{"a": "A", "b": [2, 4], "c": 3.0}]
```

#### 处理自定义类型
`json.dump()`支持`default`参数,可以定义对自定义类型的处理
```python
import json
import json_myobj

obj = json_myobj.MyObj('instance value goes here')

print('First attempt')
try:
    print(json.dumps(obj))
except TypeError as err:
    print('ERROR:', err)


def convert_to_builtin_type(obj):
    print('default(', repr(obj), ')')
    # Convert objects to a dictionary of their representation
    d = {
        '__class__': obj.__class__.__name__,
        '__module__': obj.__module__,
    }
    d.update(obj.__dict__)
    return d

print()
print('With default')
print(json.dumps(obj, default=convert_to_builtin_type))

# 输出
First attempt
ERROR: <MyObj(instance value goes here)> is not JSON serializable

With default
default( <MyObj(instance value goes here)> )
{"__class__": "MyObj", "s": "instance value goes here", "__module__": "json_myobj"}
```

#### Encoder和Decoder类
除了上述的`json.dumps()`和`json.loads()`外, 我们还可以通过JSONEncoder和JSONDecoder来处理
```python
import json
import json_myobj


class MyEncoder(json.JSONEncoder):

    def default(self, obj):
        print('default(', repr(obj), ')')
        # Convert objects to a dictionary of their representation
        d = {
            '__class__': obj.__class__.__name__,
            '__module__': obj.__module__,
        }
        d.update(obj.__dict__)
        return d


obj = json_myobj.MyObj('internal data')
print(obj)
print(MyEncoder().encode(obj))

# 输出
<MyObj(internal data)>
default( <MyObj(internal data)> )
{"s": "internal data", "__class__": "MyObj", "__module__": "json_myobj"}
```

#### 处理流和文件
`json.dump()`和`json.load()`支持对流和文件的处理

### xmlrpc.client
