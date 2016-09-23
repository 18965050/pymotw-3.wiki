## 数据压缩和归档

#### zlib
`zlib.compress()`和`zlib.decompress()`用于压缩和解压. 压缩数据有可能比元素数据大

`zlib.compress()`支持压缩级别设定. 级别越高, 压缩比越大, 但压缩过程中CPU使用率也高.

上面的两个函数使用起来有限制, 即数据的压缩和解压操作均在内存中进行. 这对于大对象数据是不行的, 可使用Compress和Decompress对象来进行数据的递增操作. 

### gzip
`gzip.open()`函数创建一个GzipFile对象.

#### 写压缩数据
```python
import gzip
import io
import os

outfilename = 'example.txt.gz'
with gzip.open(outfilename, 'wb') as output:
    with io.TextIOWrapper(output, encoding='utf-8') as enc:
        enc.write('Contents of the example file go here.\n')

print(outfilename, 'contains', os.stat(outfilename).st_size,
      'bytes')
os.system('file -b --mime {}'.format(outfilename))
```

`gzip.open()`函数还支持设定`compresslevel`参数

#### 读压缩数据
```python
import gzip
import io

with gzip.open('example.txt.gz', 'r') as input_file:
    with io.TextIOWrapper(input_file, encoding='utf-8') as dec:
        print(dec.read())
```

#### 流操作
```python
import gzip
from io import BytesIO
import binascii

uncompressed_data = b'The same line, over and over.\n' * 10
print('UNCOMPRESSED:', len(uncompressed_data))
print(uncompressed_data)

buf = BytesIO()
with gzip.GzipFile(mode='wb', fileobj=buf) as f:
    f.write(uncompressed_data)

compressed_data = buf.getvalue()
print('COMPRESSED:', len(compressed_data))
print(binascii.hexlify(compressed_data))

inbuffer = BytesIO(compressed_data)
with gzip.GzipFile(mode='rb', fileobj=inbuffer) as f:
    reread_data = f.read(len(uncompressed_data))

print('\nREREAD:', len(reread_data))
print(reread_data)
```

### bz2
bz2模块是bzip2库的接口, 提供了三种API:
- one shot: 对blob数据进行操作
- iterative: 对流数据进行操作
- file-like: 文件操作

#### one shot
`bz2.compress()`和`bz2.decompress()`

#### iterative
one shot方式适用于小数据的操作. 大数据操作需要使用`BZ2Compressor`和`BZ2Decompressor`对象. 

#### file
使用`BZ2File`

### tarfile

#### 测试是否为tar文件
```python
import tarfile

for filename in ['README.txt', 'example.tar',
                 'bad_example.tar', 'notthere.tar']:
    try:
        print('{:>15}  {}'.format(filename, tarfile.is_tarfile(
            filename)))
    except IOError as err:
        print('{:>15}  {}'.format(filename, err))

# 输出
     README.txt  False
    example.tar  [Errno 2] No such file or directory: 'example.tar'
bad_example.tar  [Errno 2] No such file or directory: 'bad_example.tar'
   notthere.tar  [Errno 2] No such file or directory: 'notthere.tar'
```

#### 读取tar文件信息
`tarfile.open()`函数返回`TarFile`对象, 可通过此对象的`getnames()`或`getmembers()`方法获取tar包文件信息

#### 抽取tar包文件
通过`TarFile`对象的`extractfile()`来抽取文件.`extractall()`来抽取所有文件 

### zipfile 
功能和tarfile模块类似. 