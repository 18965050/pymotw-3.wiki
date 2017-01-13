## 本地化和国际化

### gettext
gettext模块是对i18n的支持. 使用的话一般分为以下步骤
- 添加 `_()`函数: 将字符串转变为对`_()`函数的调用,此函数处理i18n转换的问题
- 用pygettext.py提取字符串, 此脚本会将源码中所有在`_()`函数中的字符串给提取出来
- 用翻译软件去翻译字符串. 比如Poedit, 并以一定的目录和文件名称方式保存. 比如
![gettext-i18n-fileformat](attachment/img/14/gettext-i18n-fileformat.png) 
- 给你程序加上gettext代码

	```python
	import gettext
	es = gettext.translation('guess', localedir='locale', languages=['es'])
	es.install()
	```

### locale

#### 获取当前的Locale
可通过`locale.getlocale()`来获取当前的locale
