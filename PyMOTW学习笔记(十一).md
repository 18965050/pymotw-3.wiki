## 网络

### socket - 网络通信

#### 地址, 协议族和socket类型
python支持3中协议族,分别为:
- AF_INET: IPv4地址族
- AF_INET6: IPv6地址族
- AF_UNIX: Unix Domain Socket, 允许同一机器进程间的数据传输不走网络栈

socket类型分为:
- SOCK_DGRAM: UDP
- SOCK_STREAM: TCP

##### 查询本机信息
`socket.gethostname()`获取主机名, `socket.gethostbyname()`根据主机名获取IP地址.`socket.gethostbyname_ex()`根据主机名获取额外的信息
```python
import socket

HOSTS = [
    'apu',
    'pymotw.com',
    'www.python.org',
    'nosuchname',
]

for host in HOSTS:
    print(host)
    try:
        name, aliases, addresses = socket.gethostbyname_ex(host)
        print('  Hostname:', name)
        print('  Aliases :', aliases)
        print(' Addresses:', addresses)
    except socket.error as msg:
        print('ERROR:', msg)
    print()
```

`socket.getfqdn()`获取全限定的域名,`socket.gethostbyaddr() `根据IP地址返回主机信息
`socket.getservbyname()`根据协议类型返回端口,`socket.getservbyport()`正好相反, 根据端口返回协议类型
```python
import socket
from urllib.parse import urlparse

URLS = [
    'http://www.python.org',
    'https://www.mybank.com',
    'ftp://prep.ai.mit.edu',
    'gopher://gopher.micro.umn.edu',
    'smtp://mail.example.com',
    'imap://mail.example.com',
    'imaps://mail.example.com',
    'pop3://pop.example.com',
    'pop3s://pop.example.com',
]

for url in URLS:
    parsed_url = urlparse(url)
    port = socket.getservbyname(parsed_url.scheme)
    print('{:>6} : {}'.format(parsed_url.scheme, port))

# 输出
  http : 80
 https : 443
   ftp : 21
gopher : 70
  smtp : 25
  imap : 143
 imaps : 993
  pop3 : 110
 pop3s : 995
```

##### 查询服务地址
`socket.getaddrinfo()`返回一个5元组的信息

##### IP地址表示
`socket.inet_aton()`和`socket.inet_ntoa()`返回python到C的IP地址转换和C到python的地址转换. 如果要支持IPv6的格式, 可以使用`socket.inet_pton()`和`socket.inet_ntop()`

#### TCP/IP client和server

#### UDP

#### multicast

### selectors - IO多路复用

### select 
上面的selectors模块是使用select的高阶API模块, 而select模块是使用select的低阶API模块

### socketserver - 创建server端