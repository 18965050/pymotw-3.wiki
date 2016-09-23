## 并发

### subprocess - 生成子进程
subprocess模块支持3种类型的进程通信的API:
- `run()`: python3.5中引入, 是个进程运行和收集输出的高阶API
- `call()`,`check_call()`,`check_output()`: python前面版本的高阶API
- `Popen`: 是父进程和子进程通过管道通信的低阶API

subprocess模块是用来替代`os.system()`,`os.spawnv()`等函数, 以及os和popen2模块的`popen()`,`commands()`函数. 

#### 运行外部命令
```python
import subprocess

completed = subprocess.run(['ls', '-1'])
print('returncode:', completed.returncode)
```
`subprocess.run()`方法有一个kv参数shell, 当设置为True时, 表示在一个shell窗口中执行. 还有另一个kv参数check, 当设置为True时, 会判断exitcode是否为0. 不为0则抛出CalledProcessError
```python
import subprocess

try:
    subprocess.run(['false'], check=True)
except subprocess.CalledProcessError as err:
    print('ERROR:', err)

# 输出
ERROR: Command '['false']' returned non-zero exit status 1
```

#### 获取output
`run()`的标准输入和输出默认被绑定到父进程的输入和输出. 我们可以通过设定`stdout`和`stderr`kv参数为`PIPE`来将标准输入和输出绑定到子进程上
```python
import subprocess

completed = subprocess.run(
    ['ls', '-1'],
    stdout=subprocess.PIPE,
)
print('returncode:', completed.returncode)
print('Have {} bytes in stdout:\n{}'.format(
    len(completed.stdout),
    completed.stdout.decode('utf-8'))
)

# 输出
returncode: 0
Have 522 bytes in stdout:
index.rst
interaction.py
repeater.py
signal_child.py
signal_parent.py
subprocess_check_output_error_trap_output.py
subprocess_os_system.py
subprocess_pipes.py
subprocess_popen2.py
subprocess_popen3.py
subprocess_popen4.py
subprocess_popen_read.py
subprocess_popen_write.py
subprocess_run_check.py
subprocess_run_output.py
subprocess_run_output_error.py
subprocess_run_output_error_suppress.py
subprocess_run_output_error_trap.py
subprocess_shell_variables.py
subprocess_signal_parent_shell.py
subprocess_signal_setpgrp.py
```

**说明, 对run()同时设定check=True和stdout=PIPE相当于调用check_output()函数**

要防止子进程的错误消息输出到控制台, 可设置stderr为PIPE

#### 阻止输出
可将stdout和stderr设置为DEVNULL来阻止输出

#### 直接使用管道
subprocess模块的`run()`,`call()`,`check_call()`和`check_output`等方法均是对Popen类的封装.

- 和子进程的单向通信:
如果要执行一个子进程并获取输出, 可以直接将stdout设置为PIPE并调用`communicate()`
	```python
	import subprocess
	
	print('read:')
	proc = subprocess.Popen(
	    ['echo', '"to stdout"'],
	    stdout=subprocess.PIPE,
	)
	stdout_value = proc.communicate()[0].decode('utf-8')
	print('stdout:', repr(stdout_value))
	
	# 输出
	read:
	stdout: '"to stdout"\n'
	```

如果要向子进程写入数据, 设置stdin为PIPE
	```python
	import subprocess
	
	print('write:')
	proc = subprocess.Popen(
	    ['cat', '-'],
	    stdin=subprocess.PIPE,
	)
	proc.communicate('stdin: to stdin\n'.encode('utf-8'))
	```

- 和子进程双向通信:
	```python
	import subprocess
	
	print('write:')
	proc = subprocess.Popen(
	    ['cat', '-'],
	    stdin=subprocess.PIPE,
	    stdout=subprocess.PIPE
	)
	print(proc.communicate('stdin: to stdin\n'.encode('utf-8'))[0].decode('utf-8'))
	
	# 输出
	write:
	stdin: to stdin
	```
- 捕获异常输出: 同时设置stdout和stderr为PIPE

#### 管道连接
可通过将后一个子进程的输入绑定到前一个进程的输出, 所有进程的输出绑定到标准输出的方式, 将每个进程通过管道连接起来
下面的代码类似于执行`cat index.rst | grep ".. literalinclude" | cut -f 3 -d:`命令
```python
import subprocess

cat = subprocess.Popen(
    ['cat', 'index.rst'],
    stdout=subprocess.PIPE,
)

grep = subprocess.Popen(
    ['grep', '.. literalinclude::'],
    stdin=cat.stdout,
    stdout=subprocess.PIPE,
)

cut = subprocess.Popen(
    ['cut', '-f', '3', '-d:'],
    stdin=grep.stdout,
    stdout=subprocess.PIPE,
)

end_of_pipe = cut.stdout

print('Included files:')
for line in end_of_pipe:
    print(line.decode('utf-8').strip())
```

### signal - 异步系统事件

#### 信号接收
```python
import signal
import os
import time


def receive_signal(signum, stack):
    print('Received:', signum)

# Register signal handlers
signal.signal(signal.SIGUSR1, receive_signal)
signal.signal(signal.SIGUSR2, receive_signal)

# Print the process ID so it can be used with 'kill'
# to send this program signals.
print('My PID is:', os.getpid())

while True:
    print('Waiting...')
    time.sleep(3)
```

上述脚本对SIGUSR1,SIGUSR2信号注册了`receive_signal()`处理函数, 当在另一个shell中通过kill命令发送信号时(比如`kill -USR1 <pid>`), 脚本对应的进程就会收到

#### 检索信号注册函数
可通过`getsignal(sigNum)`来获取信号注册函数. 信号注册函数也可以是SIG_IGN(如果信号被忽略), SIG_DFL(默认行为)或None(信号处理函数仅在C中注册, 未在Python中注册)

#### 发送信号
通过`os.kill()`来发送信号

另外, 对于发送SIGALARM信号可通过`signal.alarm(<timeellipse>)`方法来发送; 如果要忽略某个信号, 则注册SIG_IGN处理器即可. 

### threading - 线程

#### Thread对象
最简单的线程使用方式为构造一个Tread对象, 设置目标函数, 并调用start方法
```python
import threading


def worker():
    """thread worker function"""
    print('Worker')


threads = []
for i in range(5):
    t = threading.Thread(target=worker)
    threads.append(t)
    t.start()
```

如果线程函数带参数, 这可通过Thread的args传入
```python
import threading


def worker(num):
    """thread worker function"""
    print('Worker: %s' % num)


threads = []
for i in range(5):
    t = threading.Thread(target=worker, args=(i,))
    threads.append(t)
    t.start()
```

线程可以有名称, 这可通过设置Thread对象的name参数来指定.当不指定时, 系统会生成一个默认的名称, 形式为`Thread-%num%`
```python
t = threading.Thread(name='my_service', target=my_service)
```

当前线程可通过`threading.current_thread()`获取

#### 守护线程
守护线程是用来给用户线程服务的. 当脚本中不存在用户线程时, python脚本就可以退出了. 因此守护线程的作用是告诉python虚拟机不需要等待我结束你才能结束. 
设置守护线程可通过设置Thread的daemon=True来实现, 或通过调用`set_daemon()`方法来实现

如果要等待线程运行结束,才可以进行运行, 可通过`join()`方法来实现. 

#### 枚举线程
可通过`threading.enumerate()`方法来实现
```python
import random
import threading
import time
import logging


def worker():
    """thread worker function"""
    pause = random.randint(1, 5) / 10
    logging.debug('sleeping %0.2f', pause)
    time.sleep(pause)
    logging.debug('ending')


logging.basicConfig(
    level=logging.DEBUG,
    format='(%(threadName)-10s) %(message)s',
)

for i in range(3):
    t = threading.Thread(target=worker, daemon=True)
    t.start()

main_thread = threading.main_thread()
for t in threading.enumerate():
    if t is main_thread:
        continue
    logging.debug('joining %s', t.getName())
    t.join()
```

#### 继承Thread
实现线程还可以通过继承的方式来实现
```python
import threading
import logging


class MyThread(threading.Thread):

    def run(self):
        logging.debug('running')


logging.basicConfig(
    level=logging.DEBUG,
    format='(%(threadName)-10s) %(message)s',
)

for i in range(5):
    t = MyThread()
    t.start()
```

#### 定时线程
可通过`threading.Timer()`来创建一个定时器. 

#### 线程间的信号
一般,我们使用`threading.Event()`对象来进行线程间的信号通知
```python
import logging
import threading
import time


def wait_for_event(e):
    """Wait for the event to be set before doing anything"""
    logging.debug('wait_for_event starting')
    event_is_set = e.wait()
    logging.debug('event set: %s', event_is_set)


def wait_for_event_timeout(e, t):
    """Wait t seconds and then timeout"""
    while not e.is_set():
        logging.debug('wait_for_event_timeout starting')
        event_is_set = e.wait(t)
        logging.debug('event set: %s', event_is_set)
        if event_is_set:
            logging.debug('processing event')
        else:
            logging.debug('doing other work')


logging.basicConfig(
    level=logging.DEBUG,
    format='(%(threadName)-10s) %(message)s',
)

e = threading.Event()
t1 = threading.Thread(
    name='block',
    target=wait_for_event,
    args=(e,),
)
t1.start()

t2 = threading.Thread(
    name='nonblock',
    target=wait_for_event_timeout,
    args=(e, 2),
)
t2.start()

logging.debug('Waiting before calling Event.set()')
time.sleep(0.3)
e.set()
logging.debug('Event is set')

# 输出
(block     ) wait_for_event starting
(nonblock  ) wait_for_event_timeout starting
(MainThread) Waiting before calling Event.set()
(MainThread) Event is set
(nonblock  ) event set: True
(nonblock  ) processing event
(block     ) event set: True
```

#### 控制资源访问
在线程之间共享数据是需是线程安全的, 并考虑锁的使用.

#### 可重入锁
`threading.Lock()`返回的是个不可重入锁. 当某个线程获取锁后, 不能再获取相同的锁, 否则会一直等待. 要想获取可重入锁, 可使用`threading.RLock()`

#### 将Lock作为contextmanager
Lock可和with语句一起使用

#### 线程同步
除了使用threading.Event对象外, 还可以使用Condition对象进行线程间的同步. 
```python
import logging
import threading
import time


def consumer(cond):
    """wait for the condition and use the resource"""
    logging.debug('Starting consumer thread')
    with cond:
        cond.wait()
        logging.debug('Resource is available to consumer')


def producer(cond):
    """set up the resource to be used by the consumer"""
    logging.debug('Starting producer thread')
    with cond:
        logging.debug('Making resource available')
        cond.notifyAll()


logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s (%(threadName)-2s) %(message)s',
)

condition = threading.Condition()
c1 = threading.Thread(name='c1', target=consumer,
                      args=(condition,))
c2 = threading.Thread(name='c2', target=consumer,
                      args=(condition,))
p = threading.Thread(name='p', target=producer,
                     args=(condition,))

c1.start()
time.sleep(0.2)
c2.start()
time.sleep(0.2)
p.start()

# 输出
2016-09-20 13:31:04,685 (c1) Starting consumer thread
2016-09-20 13:31:04,885 (c2) Starting consumer thread
2016-09-20 13:31:05,085 (p ) Starting producer thread
2016-09-20 13:31:05,085 (p ) Making resource available
2016-09-20 13:31:05,085 (c1) Resource is available to consumer
2016-09-20 13:31:05,085 (c2) Resource is available to consumer
```

barrier是另一个同步机制, barrier的`abort()`方法会导致BrokenBarrierError异常抛出
```python
import threading
import time


def worker(barrier):
    print(threading.current_thread().name,
          'waiting for barrier with {} others'.format(
              barrier.n_waiting))
    try:
        worker_id = barrier.wait()
    except threading.BrokenBarrierError:
        print(threading.current_thread().name, 'aborting')
    else:
        print(threading.current_thread().name, 'after barrier',
              worker_id)


NUM_THREADS = 3

barrier = threading.Barrier(NUM_THREADS + 1)

threads = [
    threading.Thread(
        name='worker-%s' % i,
        target=worker,
        args=(barrier,),
    )
    for i in range(NUM_THREADS)
]

for t in threads:
    print(t.name, 'starting')
    t.start()
    time.sleep(0.1)

barrier.abort()

for t in threads:
    t.join()

# 输出
worker-0 starting
worker-0 waiting for barrier with 0 others
worker-1 starting
worker-1 waiting for barrier with 1 others
worker-2 starting
worker-2 waiting for barrier with 2 others
worker-0 aborting
worker-1 aborting
worker-2 aborting
```

#### 控制资源访问的有限并发
比如,类似于资源池, 对有限的资源进行并发访问的控制, 这可以通过Semaphone来实现. 
```python
import logging
import random
import threading
import time


class ActivePool:

    def __init__(self):
        super(ActivePool, self).__init__()
        self.active = []
        self.lock = threading.Lock()

    def makeActive(self, name):
        with self.lock:
            self.active.append(name)
            logging.debug('Running: %s', self.active)

    def makeInactive(self, name):
        with self.lock:
            self.active.remove(name)
            logging.debug('Running: %s', self.active)


def worker(s, pool):
    logging.debug('Waiting to join the pool')
    with s:
        name = threading.current_thread().getName()
        pool.makeActive(name)
        time.sleep(0.1)
        pool.makeInactive(name)


logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s (%(threadName)-2s) %(message)s',
)

pool = ActivePool()
s = threading.Semaphore(2)
for i in range(4):
    t = threading.Thread(
        target=worker,
        name=str(i),
        args=(s, pool),
    )
    t.start()

# 输出
2016-09-20 13:44:50,323 (0 ) Waiting to join the pool
2016-09-20 13:44:50,323 (0 ) Running: ['0']
2016-09-20 13:44:50,324 (1 ) Waiting to join the pool
2016-09-20 13:44:50,324 (1 ) Running: ['0', '1']
2016-09-20 13:44:50,324 (2 ) Waiting to join the pool
2016-09-20 13:44:50,325 (3 ) Waiting to join the pool
2016-09-20 13:44:50,423 (0 ) Running: ['1']
2016-09-20 13:44:50,423 (2 ) Running: ['1', '2']
2016-09-20 13:44:50,424 (1 ) Running: ['2']
2016-09-20 13:44:50,424 (3 ) Running: ['2', '3']
2016-09-20 13:44:50,523 (2 ) Running: ['3']
2016-09-20 13:44:50,524 (3 ) Running: []
```

#### 线程特定数据
`threading.local()`返回线程本地对象.
```python
import random
import threading
import logging


def show_value(data):
    try:
        val = data.value
    except AttributeError:
        logging.debug('No value yet')
    else:
        logging.debug('value=%s', val)


def worker(data):
    show_value(data)
    data.value = random.randint(1, 100)
    show_value(data)


logging.basicConfig(
    level=logging.DEBUG,
    format='(%(threadName)-10s) %(message)s',
)

local_data = threading.local()
show_value(local_data)
local_data.value = 1000
show_value(local_data)

for i in range(2):
    t = threading.Thread(target=worker, args=(local_data,))
    t.start()

# 输出
(MainThread) No value yet
(MainThread) value=1000
(Thread-6  ) No value yet
(Thread-6  ) value=36
(Thread-7  ) No value yet
(Thread-7  ) value=10
```

### multiprocessing
multiprocessing模块和threading模块的结构大体类似. 

#### 基础
以构造`multiprocessing.Process()`的方式来创建进程
**使用multiprocessing模块需要特别注意进行`__main__`判断, 否则会导致目标对象所在的脚本被无限循环加载而出现死循环**

#### 进程名称

#### daemon 进程

#### 进程等待

#### 进程终止
调用`Process.terminate()`方法来终止进程. 注意,调用此方法后需要再调用`join()`方法来获取终结状态

#### 退出状态码
![multiprocessing-exit-codes](attachment/img/10/multiprocessing-exit-codes.png) 

#### 继承方式实现多进程

#### 进程间消息传递
一般使用`multiprocessing.Queue()`来进行进程间的消息传递
```python
import multiprocessing


class MyFancyClass:

    def __init__(self, name):
        self.name = name

    def do_something(self):
        proc_name = multiprocessing.current_process().name
        print('Doing something fancy in {} for {}!'.format(
            proc_name, self.name))


def worker(q):
    obj = q.get()
    obj.do_something()


if __name__ == '__main__':
    queue = multiprocessing.Queue()

    p = multiprocessing.Process(target=worker, args=(queue,))
    p.start()

    queue.put(MyFancyClass('Fancy Dan'))

    # Wait for the worker to finish
    queue.close()
    queue.join_thread()
    p.join()

# 输出
Doing something fancy in Process-1 for Fancy Dan!
```

#### 进程间信号使用
使用`multiprocessing.Event()`

### asyncio - 异步IO, 事件流和并发工具
和threading模块通过线程来实现并发以及multiprocessing模块通过多进程来实现并发不同, asyncio模块使用单线程, 单进程的方式来进行应用任务的控制. 通过切换任务的上下文来实现任务的切换处理.

asyncio模块的核心是事件循环. 对事件循环的放弃控制在python中称为协程. 协程和generator函数类似. 事实上, 在python3.5之前的版本中可用generator来实现协程. 

**这部分内容准备暂时放弃, 原因在于: (1)协程比较难于理解和使用; (2)这部分变化比较大; (3)有类似的框架实现此模块相同的功能.**

#### 使用协程来协调多任务执行

##### 启动协程
```python

import asyncio


async def coroutine():	# 协程
    print('in coroutine')


event_loop = asyncio.get_event_loop()
try:
    print('entering event loop')
    event_loop.run_until_complete(
        coroutine()
    )
finally:
    print('closing event loop')
    event_loop.close()

# 输出
entering event loop
in coroutine
closing event loop
```

##### 获取协程返回值
```python
import asyncio


async def coroutine():
    print('in coroutine')
    return 'result'


event_loop = asyncio.get_event_loop()
try:
    return_value = event_loop.run_until_complete(
        coroutine()
    )
    print('it returned: {!r}'.format(return_value))
finally:
    event_loop.close()

# 输出
in coroutine
it returned: 'result'
```

##### 协程链
一个协程可以再启动另一个协程并等待返回.
```python
import asyncio


async def outer():
    print('in outer')
    print('waiting for result1')
    result1 = await phase1()
    print('waiting for result2')
    result2 = await phase2(result1)
    return (result1, result2)


async def phase1():
    print('in phase1')
    return 'result1'


async def phase2(arg):
    print('in phase2')
    return 'result2 derived from {}'.format(arg)


event_loop = asyncio.get_event_loop()
try:
    return_value = event_loop.run_until_complete(outer())
    print('return value: {!r}'.format(return_value))
finally:
    event_loop.close()

# 输出
in outer
waiting for result1
in phase1
waiting for result2
in phase2
return value: ('result1', 'result2 derived from result1')
```

##### 使用generator来替代协程
上面的例子使用generator实现为:
```python
import asyncio


@asyncio.coroutine
def outer():
    print('in outer')
    print('waiting for result1')
    result1 = yield from phase1()
    print('waiting for result2')
    result2 = yield from phase2(result1)
    return (result1, result2)


@asyncio.coroutine
def phase1():
    print('in phase1')
    return 'result1'


@asyncio.coroutine
def phase2(arg):
    print('in phase2')
    return 'result2 derived from {}'.format(arg)


event_loop = asyncio.get_event_loop()
try:
    return_value = event_loop.run_until_complete(outer())
    print('return value: {!r}'.format(return_value))
finally:
    event_loop.close()
```

#### 普通方法定时调用
可通过`event_loop.call_soon()`,`event_loop.call_later()`或`event_loop.call_at()`方法实现

#### 异步产生结果
使用Future来获取异步执行结果. 
```python
import asyncio


def mark_done(future, result):
    print('setting future result to {!r}'.format(result))
    future.set_result(result)


event_loop = asyncio.get_event_loop()
try:
    all_done = asyncio.Future()

    print('scheduling mark_done')
    event_loop.call_soon(mark_done, all_done, 'the result')

    print('entering event loop')
    result = event_loop.run_until_complete(all_done)
    print('returned result: {!r}'.format(result))
finally:
    print('closing event loop')
    event_loop.close()

print('future result: {!r}'.format(all_done.result()))

# 输出
scheduling mark_done
entering event loop
setting future result to 'the result'
returned result: 'the result'
closing event loop
future result: 'the result'
```

Future还可以注册一个回调函数
```python
import asyncio
import functools


def callback(n, future):
    print('{}: future done: {}'.format(n, future.result()))


event_loop = asyncio.get_event_loop()
try:
    print('registering callbacks on future')
    all_done = asyncio.Future()
    all_done.add_done_callback(functools.partial(callback, 1))
    all_done.add_done_callback(functools.partial(callback, 2))

    print('setting result of future')
    all_done.set_result('the result')

    print('entering event loop')
    event_loop.run_until_complete(all_done)
finally:
    event_loop.close()

# 输出
registering callbacks on future
setting result of future
entering event loop
1: future done: the result
2: future done: the result
```

#### 并发任务执行
```python
import asyncio


async def task_func():
    print('in task_func')
    return 'the result'


event_loop = asyncio.get_event_loop()
try:
    print('creating task')
    task = event_loop.create_task(task_func())
    print('task: {!r}'.format(task))

    print('entering event loop')
    return_value = event_loop.run_until_complete(task)
    print('task: {!r}'.format(task))
    print('return value: {!r}'.format(return_value))
finally:
    event_loop.close()

print('task result: {!r}'.format(task.result()))

# 输出
creating task
task: <Task pending coro=<task_func() running at L:/github/pymotw/pymotw-3/source/asyncio/asyncio_create_task.py:12>>
entering event loop
in task_func
task: <Task finished coro=<task_func() done, defined at L:/github/pymotw/pymotw-3/source/asyncio/asyncio_create_task.py:12> result='the result'>
return value: 'the result'
task result: 'the result'
```

任务还可以通过`cancel()`方法取消

#### 使用控制结构来组合协程

##### 多协程等待
```python
import asyncio
import functools


async def phase(i):
    print('in phase {}'.format(i))
    await asyncio.sleep(0.1 * i)
    print('done with phase {}'.format(i))
    return 'phase {} result'.format(i)


async def main(num_phases):
    print('starting main')
    phases = [
        phase(i)
        for i in range(num_phases)
    ]
    print('waiting for phases to complete')
    completed, pending = await asyncio.wait(phases)
    results = [t.result() for t in completed]
    print('results: {!r}'.format(results))


event_loop = asyncio.get_event_loop()
try:
    event_loop.run_until_complete(main(3))
finally:
    event_loop.close()

# 输出
starting main
waiting for phases to complete
in phase 1
in phase 2
in phase 0
done with phase 0
done with phase 1
done with phase 2
results: ['phase 0 result', 'phase 2 result', 'phase 1 result']
```

##### 从协程获取结果

### concurrent.futures - 线程或进程池的使用
```python
from concurrent import futures
import threading
import time


def task(n):
    print('{}: sleeping {}'.format(
        threading.current_thread().name,
        n)
    )
    time.sleep(n / 10)
    print('{}: done with {}'.format(
        threading.current_thread().name,
        n)
    )
    return n / 10


ex = futures.ThreadPoolExecutor(max_workers=2)
print('main: starting')
results = ex.map(task, range(5, 0, -1))
print('main: unprocessed results {}'.format(results))
print('main: waiting for real results')
real_results = list(results)
print('main: results: {}'.format(real_results))

# 输出
main: starting
Thread-1: sleeping 5
Thread-2: sleeping 4
main: unprocessed results <generator object Executor.map.<locals>.result_iterator at 0x0000000002859B48>
main: waiting for real results
Thread-2: done with 4
Thread-2: sleeping 3
Thread-1: done with 5
Thread-1: sleeping 2
Thread-1: done with 2
Thread-1: sleeping 1
Thread-2: done with 3
Thread-1: done with 1
main: results: [0.5, 0.4, 0.3, 0.2, 0.1]
```
上述例子中, 除了使用`map()`来传递参数外, 还可以通过`submit()`来传递参数
```python
from concurrent import futures
import threading
import time


def task(n):
    print('{}: sleeping {}'.format(
        threading.current_thread().name,
        n)
    )
    time.sleep(n / 10)
    print('{}: done with {}'.format(
        threading.current_thread().name,
        n)
    )
    return n / 10


ex = futures.ThreadPoolExecutor(max_workers=2)
print('main: starting')
f = ex.submit(task, 5)
print('main: future: {}'.format(f))
print('main: waiting for results')
result = f.result()
print('main: result: {}'.format(result))
print('main: future after result: {}'.format(f))

# 输出
main: starting
Thread-1: sleeping 5
main: future: <Future at 0xdafc18 state=running>
main: waiting for results
Thread-1: done with 5
main: result: 0.5
main: future after result: <Future at 0xdafc18 state=finished returned float>
```

Future的`result()`方法会阻塞直到任务完成, 或被取消. 我们可以使用`future.as_completed()`方法来等待任务完成

