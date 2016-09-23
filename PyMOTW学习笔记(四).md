## 日期和时间

### time - 时间
不同的时间实现依据不同平台, 可以使用`get_clock_info()`来获取当前实现的基本信息

```python
import textwrap
import time

available_clocks = [
    ('clock', time.clock),
    ('monotonic', time.monotonic),
    ('perf_counter', time.perf_counter),
    ('process_time', time.process_time),
    ('time', time.time),
]

for clock_name, func in available_clocks:
    print(textwrap.dedent('''\
    {name}:
        adjustable    : {info.adjustable}
        implementation: {info.implementation}
        monotonic     : {info.monotonic}
        resolution    : {info.resolution}
        current       : {current}
    ''').format(
        name=clock_name,
        info=time.get_clock_info(clock_name),
        current=func())
    )
```

`time()`函数用于返回1970-1-1之后的一个时间值, `ctime()`用于返回可读的时间值

```python
import time

print('The time is      :', time.ctime())
later = time.time() + 15
print('15 secs from now :', time.ctime(later))

# 输出
The time is      : Sun Sep 18 13:44:27 2016
15 secs from now : Sun Sep 18 13:44:42 2016
```

`time()`函数返回的是系统时间, 此时间可能被用户修改,因此在进行耗时统计时有时候并不正确. 这可以通过`monotonic()`函数来计时
```python
import time

start = time.monotonic()
time.sleep(0.1)
end = time.monotonic()
print('start : {:>9.2f}'.format(start))
print('end   : {:>9.2f}'.format(end))
print('span  : {:>9.2f}'.format(end - start))

# 输出
start :  17340.37
end   :  17340.48
span  :      0.11
```

`clock()`返回的是处理器时钟时间.如果处理器没干任何事, `clock()`返回的时间值不会走(python3.5中, 似乎不是如此)
```python
import time

template = '{} - {:0.2f} - {:0.2f}'

print(template.format(
    time.ctime(), time.time(), time.clock())
)

for i in range(3, 0, -1):
    print('Sleeping', i)
    time.sleep(i)
    print(template.format(
        time.ctime(), time.time(), time.clock())
    )

# 输出
Sun Aug 14 14:10:34 2016 - 1471198234.28 - 0.03
Sleeping 3
Sun Aug 14 14:10:37 2016 - 1471198237.28 - 0.03
Sleeping 2
Sun Aug 14 14:10:39 2016 - 1471198239.29 - 0.03
Sleeping 1
Sun Aug 14 14:10:40 2016 - 1471198240.29 - 0.03
```

`perf_counter()`提供了高精确度的时钟计时来测量性能. 

`time()`函数返回的是时间的流逝值, 但有些函数能返回`struct_time`数据结构,便于解析里面的内容. 
```python
import time


def show_struct(s):
    print('  tm_year :', s.tm_year)
    print('  tm_mon  :', s.tm_mon)
    print('  tm_mday :', s.tm_mday)
    print('  tm_hour :', s.tm_hour)
    print('  tm_min  :', s.tm_min)
    print('  tm_sec  :', s.tm_sec)
    print('  tm_wday :', s.tm_wday)
    print('  tm_yday :', s.tm_yday)
    print('  tm_isdst:', s.tm_isdst)

print('gmtime:')
show_struct(time.gmtime())
print('\nlocaltime:')
show_struct(time.localtime())
print('\nmktime:', time.mktime(time.localtime()))

# 输出
gmtime:
  tm_year : 2016
  tm_mon  : 8
  tm_mday : 14
  tm_hour : 18
  tm_min  : 10
  tm_sec  : 42
  tm_wday : 6
  tm_yday : 227
  tm_isdst: 0

localtime:
  tm_year : 2016
  tm_mon  : 8
  tm_mday : 14
  tm_hour : 14
  tm_min  : 10
  tm_sec  : 42
  tm_wday : 6
  tm_yday : 227
  tm_isdst: 1

mktime: 1471198242.0
```

`tzset()`可用来设置时区. 注意: windows系统没提供这个函数

`strptime()`函数可将日期字符串转换为`struct_time`对象,`strftime()`则相反
```python
import time


def show_struct(s):
    print('  tm_year :', s.tm_year)
    print('  tm_mon  :', s.tm_mon)
    print('  tm_mday :', s.tm_mday)
    print('  tm_hour :', s.tm_hour)
    print('  tm_min  :', s.tm_min)
    print('  tm_sec  :', s.tm_sec)
    print('  tm_wday :', s.tm_wday)
    print('  tm_yday :', s.tm_yday)
    print('  tm_isdst:', s.tm_isdst)

now = time.ctime()
print('Now:', now)

parsed = time.strptime(now)
print('\nParsed:')
show_struct(parsed)

print('\nFormatted:',
      time.strftime("%a %b %d %H:%M:%S %Y", parsed))

# 输出
Now: Sun Sep 18 14:20:32 2016

Parsed:
  tm_year : 2016
  tm_mon  : 9
  tm_mday : 18
  tm_hour : 14
  tm_min  : 20
  tm_sec  : 32
  tm_wday : 6
  tm_yday : 262
  tm_isdst: -1

Formatted: Sun Sep 18 14:20:32 2016
```

### datetime - 日期和时间操作
datetime模块用来取代time模块

#### 时间操作
```python
import datetime

t = datetime.time(1, 2, 3)
print(t)
print('hour       :', t.hour)
print('minute     :', t.minute)
print('second     :', t.second)
print('microsecond:', t.microsecond)
print('tzinfo     :', t.tzinfo)

# 输出
01:02:03
hour       : 1
minute     : 2
second     : 3
microsecond: 0
tzinfo     : None
```

time实例仅包含时间相关的信息, 而没有日期相关的信息

#### 日期操作
`today()`对象用于表示当前日期时间
```python
import datetime

today = datetime.date.today()
print(today)
print('ctime  :', today.ctime())
tt = today.timetuple()
print('tuple  : tm_year  =', tt.tm_year)
print('         tm_mon   =', tt.tm_mon)
print('         tm_mday  =', tt.tm_mday)
print('         tm_hour  =', tt.tm_hour)
print('         tm_min   =', tt.tm_min)
print('         tm_sec   =', tt.tm_sec)
print('         tm_wday  =', tt.tm_wday)
print('         tm_yday  =', tt.tm_yday)
print('         tm_isdst =', tt.tm_isdst)
print('ordinal:', today.toordinal())
print('Year   :', today.year)
print('Mon    :', today.month)
print('Day    :', today.day)

# 输出
2016-09-18
ctime  : Sun Sep 18 00:00:00 2016
tuple  : tm_year  = 2016
         tm_mon   = 9
         tm_mday  = 18
         tm_hour  = 0
         tm_min   = 0
         tm_sec   = 0
         tm_wday  = 6
         tm_yday  = 262
         tm_isdst = -1
ordinal: 736225
Year   : 2016
Mon    : 9
Day    : 18
```

timestamp和date之间的转换
```python
import datetime
import time

o = 733114
print('o               :', o)
print('fromordinal(o)  :', datetime.date.fromordinal(o))

t = time.time()
print('t               :', t)
print('fromtimestamp(t):', datetime.date.fromtimestamp(t))

# 输出
o               : 733114
fromordinal(o)  : 2008-03-13
t               : 1474181508.732019
fromtimestamp(t): 2016-09-18
```

`replace()`函数可用来修改日期
```python
import datetime

d1 = datetime.date(2008, 3, 29)
print('d1:', d1.ctime())

d2 = d1.replace(year=2009)
print('d2:', d2.ctime())

# 输出
d1: Sat Mar 29 00:00:00 2008
d2: Sun Mar 29 00:00:00 2009
```

#### timedelta 
`timedelta()`对象返回时间差, 此对象还支持操作符重载
```python
import datetime

one_day = datetime.timedelta(days=1)
print('1 day    :', one_day)
print('5 days   :', one_day * 5)
print('1.5 days :', one_day * 1.5)
print('1/4 day  :', one_day / 4)

# assume an hour for lunch
work_day = datetime.timedelta(hours=7)
meeting_length = datetime.timedelta(hours=1)
print('meetings per day :', work_day / meeting_length)

# 输出
1 day    : 1 day, 0:00:00
5 days   : 5 days, 0:00:00
1.5 days : 1 day, 12:00:00
1/4 day  : 6:00:00
meetings per day : 7.0
```

#### 日期计算
```python
import datetime

today = datetime.date.today()
print('Today    :', today)

one_day = datetime.timedelta(days=1)
print('One day  :', one_day)

yesterday = today - one_day
print('Yesterday:', yesterday)

tomorrow = today + one_day
print('Tomorrow :', tomorrow)

print()
print('tomorrow - yesterday:', tomorrow - yesterday)
print('yesterday - tomorrow:', yesterday - tomorrow)

# 输出
Today    : 2016-09-18
One day  : 1 day, 0:00:00
Yesterday: 2016-09-17
Tomorrow : 2016-09-19

tomorrow - yesterday: 2 days, 0:00:00
yesterday - tomorrow: -2 days, 0:00:00
```

#### 结合日期和时间使用
```python
import datetime

print('Now    :', datetime.datetime.now())
print('Today  :', datetime.datetime.today())
print('UTC Now:', datetime.datetime.utcnow())
print

FIELDS = [
    'year', 'month', 'day',
    'hour', 'minute', 'second',
    'microsecond',
]

d = datetime.datetime.now()
for attr in FIELDS:
    print('{:15}: {}'.format(attr, getattr(d, attr)))

# 输出
Now    : 2016-09-18 15:06:29.683018
Today  : 2016-09-18 15:06:29.683019
UTC Now: 2016-09-18 07:06:29.683018
year           : 2016
month          : 9
day            : 18
hour           : 15
minute         : 6
second         : 29
microsecond    : 683018
```

#### 格式化和解析
```python
import datetime

format = "%a %b %d %H:%M:%S %Y"

today = datetime.datetime.today()
print('ISO     :', today)

s = today.strftime(format)
print('strftime:', s)

d = datetime.datetime.strptime(s, format)
print('strptime:', d.strftime(format))

# 输出
ISO     : 2016-09-18 15:09:41.057019
strftime: Sun Sep 18 15:09:41 2016
strptime: Sun Sep 18 15:09:41 2016
```

![datetime-format-codes](attachment/img/4/datetime-format-codes.png) 

### calendar - 和日期一起使用
`prmonth()`以文本方式输出某个月的月历
```python
import calendar

c = calendar.TextCalendar(calendar.SUNDAY)
c.prmonth(2015, 7)

# 输出
     July 2015
Su Mo Tu We Th Fr Sa
          1  2  3  4
 5  6  7  8  9 10 11
12 13 14 15 16 17 18
19 20 21 22 23 24 25
26 27 28 29 30 31
```

