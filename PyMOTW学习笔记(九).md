## 密码学

### hashlib - 秘钥hash和消息摘要

#### hash算法
查询可用的hash算法
```python
import hashlib


print('Guaranteed:\n{}\n'.format(
    ', '.join(sorted(hashlib.algorithms_guaranteed))))
print('Available:\n{}'.format(
    ', '.join(sorted(hashlib.algorithms_available))))

# 输出
Guaranteed:
md5, sha1, sha224, sha256, sha384, sha512

Available:
DSA, DSA-SHA, MD4, MD5, RIPEMD160, SHA, SHA1, SHA224, SHA256, SHA384, SHA512, dsaEncryption, dsaWithSHA, ecdsa-with-SHA1, md4, md5, ripemd160, sha, sha1, sha224, sha256, sha384, sha512, whirlpool
```

#### MD5
```python
import hashlib

from hashlib_data import lorem

h = hashlib.md5()
h.update(lorem.encode('utf-8'))
print(h.hexdigest())

# 输出
3f2fd2c9e25d60fb0fa5d593b802b7a8
```

#### SHA1
```python
import hashlib

from hashlib_data import lorem

h = hashlib.sha1()
h.update(lorem.encode('utf-8'))
print(h.hexdigest())

# 输出
ea360b288b3dd178fe2625f55b2959bf1dba6eef
```

#### 增量update
hash算法中的`update()`做的是增量的操作, 即无论是一次性对整个原文做hash update,还是对原文分段分别做hash update, 其最终的结果是一样的
```python
import hashlib

from hashlib_data import lorem

h = hashlib.md5()
h.update(lorem.encode('utf-8'))
all_at_once = h.hexdigest()


def chunkize(size, text):
    "Return parts of the text in size-based increments."
    start = 0
    while start < len(text):
        chunk = text[start:start + size]
        yield chunk
        start += size
    return

h = hashlib.md5()
for chunk in chunkize(64, lorem.encode('utf-8')):
    h.update(chunk)
line_by_line = h.hexdigest()

print('All at once :', all_at_once)
print('Line by line:', line_by_line)
print('Same        :', (all_at_once == line_by_line))

# 输出
All at once : 3f2fd2c9e25d60fb0fa5d593b802b7a8
Line by line: 3f2fd2c9e25d60fb0fa5d593b802b7a8
Same        : True
```

### hmac - 签名和认证
hmac模块用于验证数据传送的完整性. 基本的理念是对原数据和秘钥组合求hash值. hash结果用于判断传输过程中数据是否授信.

#### 消息签名
```python
import hmac

digest_maker = hmac.new(b'secret-shared-key-goes-here')

with open('lorem.txt', 'rb') as f:
    while True:
        block = f.read(1024)
        if not block:
            break
        digest_maker.update(block)

digest = digest_maker.hexdigest()
print(digest)

# 输出
4bcb287e284f8c21e87e14ba2dc40b16
```

上述例子默认使用MD5 hash算法, 我们也可以替换为其他hash算法. 比如:
```python
digest_maker = hmac.new(
    b'secret-shared-key-goes-here',
    b'',
    'sha1',
)
```