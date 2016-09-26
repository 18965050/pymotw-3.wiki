## 模块和包

### pkgutil - 包工具
pkgutil模块包含修改import规则的函数和加载非代码的资源. 

#### 包导入路径
`extend_path()`函数用来修改当导入子模块时的搜索路径,这样, 若干个不同的目录组合成一个目录.这可用来覆盖包安装版本为开发版本,或结合不同平台特性和同享模块到一个包名词空间中. 
```python
import pkgutil
__path__ = pkgutil.extend_path(__path__, __name__)
```

### zipiimport - 从zip文件中加载python代码
