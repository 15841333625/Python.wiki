## 上课用jupyter敲代码，需要用到statsmodels模块
### pip 下载 statsmodels 模块，`pip install statsmodels`, 然后。。。  
```
---------------------------------------------------------------------------
AttributeError                            Traceback (most recent call last)
<ipython-input-2-f1e071651694> in <module>()
----> 1 import statsmodels.api as sm
      2 x = sm.add_constant(df['height'])
      3 y = df['weight']
      4 x.sample(6)

E:\Python\anaconda\Anaconda3\lib\site-packages\statsmodels\api.py in <module>()
     33 from .graphics.gofplots import qqplot, qqplot_2samples, qqline, ProbPlot
     34 from .graphics import api as graphics
---> 35 from .stats import api as stats
     36 from .emplike import api as emplike
     37 from .duration import api as duration

E:\Python\anaconda\Anaconda3\lib\site-packages\statsmodels\stats\api.py in <module>()
     63                                                   Table,
     64                                                   StratifiedTable)
---> 65 from .mediation import Mediation

E:\Python\anaconda\Anaconda3\lib\site-packages\statsmodels\stats\mediation.py in <module>()
     20 import pandas as pd
     21 from statsmodels.graphics.utils import maybe_name_or_idx
---> 22 import statsmodels.compat.pandas as pdc  # pragma: no cover
     23 
     24 

AttributeError: module 'statsmodels' has no attribute 'compat'  
```
### 去stackoverflow上搜索一番，可能是statsmodels安装有问题，解决方法是 `pip uninstall statsmodels` `pip install statsmodels`操作一番，然而当我操作`pip uninstall statsmodels`时。。。  
```
Proceed (y/n)? y
Exception:
Traceback (most recent call last):
  File "E:\Python\anaconda\Anaconda3\lib\shutil.py", line 544, in move
    os.rename(src, real_dst)
OSError: [WinError 17] 系统无法将文件移到不同的磁盘驱动器。: 'e:\\python\\anaconda\\anaconda3\\lib\\site-packages\\statsmodels\\nonparametric\\_smoothers_lowess.cp36-win_amd64.pyd' -> 'C:\\Users\\lenovo\\AppData\\Local\\Temp\\pip-f_n2x5k_-uninstall\\python\\anaconda\\anaconda3\\lib\\site-packages\\statsmodels\\nonparametric\\_smoothers_lowess.cp36-win_amd64.pyd'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\basecommand.py", line 215, in main
    status = self.run(options, args)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\commands\uninstall.py", line 76, in run
    requirement_set.uninstall(auto_confirm=options.yes)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\req\req_set.py", line 346, in uninstall
    req.uninstall(auto_confirm=auto_confirm)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\req\req_install.py", line 754, in uninstall
    paths_to_remove.remove(auto_confirm)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\req\req_uninstall.py", line 115, in remove
    renames(path, new_path)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\utils\__init__.py", line 267, in renames
    shutil.move(old, new)
  File "E:\Python\anaconda\Anaconda3\lib\shutil.py", line 559, in move
    os.unlink(src)
PermissionError: [WinError 5] 拒绝访问。: 'e:\\python\\anaconda\\anaconda3\\lib\\site-packages\\statsmodels\\nonparametric\\_smoothers_lowess.cp36-win_amd64.pyd'
You are using pip version 9.0.3, however version 18.0 is available.
You should consider upgrading via the 'python -m pip install --upgrade pip' command.  
```
### 上网一搜，发现是权限问题，然后切换到管理员模式运行cmd，继续`pip uninstall statsmodels`，发现竟然已经卸载了？？？说好的error呢？？？但是无所谓，既然已经卸载了，那我们就继续好了，然后我`pip install statsmodels`，然而。。。  
```
C:\WINDOWS\system32>pip install statsmodels
Collecting statsmodels
  Using cached https://files.pythonhosted.org/packages/77/2b/8ba61399b31f984c263b177c2e2547a34f0d4d972a24a51fc77c376079b0/statsmodels-0.9.0-cp36-cp36m-win_amd64.whl
Installing collected packages: statsmodels
Exception:
Traceback (most recent call last):
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\basecommand.py", line 215, in main
    status = self.run(options, args)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\commands\install.py", line 342, in run
    prefix=options.prefix_path,
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\req\req_set.py", line 784, in install
    **kwargs
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\req\req_install.py", line 851, in install
    self.move_wheel_files(self.source_dir, root=root, prefix=prefix)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\req\req_install.py", line 1064, in move_wheel_files
    isolated=self.isolated,
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\wheel.py", line 345, in move_wheel_files
    clobber(source, lib_dir, True)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\wheel.py", line 323, in clobber
    shutil.copyfile(srcfile, destfile)
  File "E:\Python\anaconda\Anaconda3\lib\shutil.py", line 121, in copyfile
    with open(dst, 'wb') as fdst:
PermissionError: [Errno 13] Permission denied: 'E:\\Python\\anaconda\\Anaconda3\\Lib\\site-packages\\statsmodels\\nonparametric\\linbin.cp36-win_amd64.pyd'
You are using pip version 9.0.3, however version 18.0 is available.
You should consider upgrading via the 'python -m pip install --upgrade pip' command.  
```
### 解决方法是加上 --user, 表示只为当前用户安装，不为全局安装，so 我 `pip install statsmodels --user`，非常好，终于成功安装了
```  
C:\WINDOWS\system32>pip install statsmodels --user
Collecting statsmodels
  Using cached https://files.pythonhosted.org/packages/77/2b/8ba61399b31f984c263b177c2e2547a34f0d4d972a24a51fc77c376079b0/statsmodels-0.9.0-cp36-cp36m-win_amd64.whl
Installing collected packages: statsmodels
Successfully installed statsmodels-0.9.0  
```
### 然后我兴高采烈又试了一遍`import statsmodels.api as sm`, but...  
```
AttributeError                            Traceback (most recent call last)
<ipython-input-4-f1e071651694> in <module>()
----> 1 import statsmodels.api as sm
      2 x = sm.add_constant(df['height'])
      3 y = df['weight']
      4 x.sample(6)

E:\Python\anaconda\Anaconda3\lib\site-packages\statsmodels\api.py in <module>()
     33 from .graphics.gofplots import qqplot, qqplot_2samples, qqline, ProbPlot
     34 from .graphics import api as graphics
---> 35 from .stats import api as stats
     36 from .emplike import api as emplike
     37 from .duration import api as duration

E:\Python\anaconda\Anaconda3\lib\site-packages\statsmodels\stats\api.py in <module>()
     63                                                   Table,
     64                                                   StratifiedTable)
---> 65 from .mediation import Mediation

E:\Python\anaconda\Anaconda3\lib\site-packages\statsmodels\stats\mediation.py in <module>()
     20 import pandas as pd
     21 from statsmodels.graphics.utils import maybe_name_or_idx
---> 22 import statsmodels.compat.pandas as pdc  # pragma: no cover
     23 
     24 

AttributeError: module 'statsmodels' has no attribute 'compat'  
```
### ？？？仿佛在逗我，难道是pip版本的原因？于是我尝试按照提示对pip进行升级`python -m pip install --upgrade pip`,然后。。。  
```
C:\WINDOWS\system32>python -m pip install --upgrade pip
Collecting pip
  Using cached https://files.pythonhosted.org/packages/5f/25/e52d3f31441505a5f3af41213346e5b6c221c9e086a166f3703d2ddaf940/pip-18.0-py2.py3-none-any.whl
Installing collected packages: pip
  Found existing installation: pip 9.0.3
    Uninstalling pip-9.0.3:
      Successfully uninstalled pip-9.0.3
  Rolling back uninstall of pip
Exception:
Traceback (most recent call last):
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\basecommand.py", line 215, in main
    status = self.run(options, args)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\commands\install.py", line 342, in run
    prefix=options.prefix_path,
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\req\req_set.py", line 784, in install
    **kwargs
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\req\req_install.py", line 851, in install
    self.move_wheel_files(self.source_dir, root=root, prefix=prefix)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\req\req_install.py", line 1064, in move_wheel_files
    isolated=self.isolated,
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\wheel.py", line 462, in move_wheel_files
    generated.extend(maker.make(spec))
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\_vendor\distlib\scripts.py", line 372, in make
    self._make_script(entry, filenames, options=options)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\_vendor\distlib\scripts.py", line 276, in _make_script
    self._write_script(scriptnames, shebang, script, filenames, ext)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\_vendor\distlib\scripts.py", line 212, in _write_script
    launcher = self._get_launcher('t')
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\_vendor\distlib\scripts.py", line 351, in _get_launcher
    result = finder(distlib_package).find(name).bytes
AttributeError: 'NoneType' object has no attribute 'bytes'
You are using pip version 9.0.3, however version 18.0 is available.
You should consider upgrading via the 'python -m pip install --upgrade pip' command.
```
### 我？？？stackoverflow上的方法：[stackoverflow](https://stackoverflow.com/questions/52460484/python-3-5-pip-9-attributeerror-nonetype-object-has-no-attribute-bytes), 具体来说就是到[pip](https://pypi.org/simple/pip/)上下载最后一个.whl文件，下载完成后在同一个文件夹下打开WindowsPowerShell，然后执行`pip install pip-18.0-py2.py3-none-any.whl`, 我试了，然而，，，只是这个文件换了个地方。。。  
```
PS E:\Python> pip install pip-18.0-py2.py3-none-any.whl
Processing e:\python\pip-18.0-py2.py3-none-any.whl
Installing collected packages: pip
  Found existing installation: pip 9.0.3
    Uninstalling pip-9.0.3:
      Successfully uninstalled pip-9.0.3
  Rolling back uninstall of pip
Exception:
Traceback (most recent call last):
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\basecommand.py", line 215, in main
    status = self.run(options, args)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\commands\install.py", line 342, in run
    prefix=options.prefix_path,
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\req\req_set.py", line 784, in install
    **kwargs
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\req\req_install.py", line 851, in install
    self.move_wheel_files(self.source_dir, root=root, prefix=prefix)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\req\req_install.py", line 1064, in move_wheel_files
    isolated=self.isolated,
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\wheel.py", line 462, in move_wheel_files
    generated.extend(maker.make(spec))
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\_vendor\distlib\scripts.py", line 372, in make
    self._make_script(entry, filenames, options=options)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\_vendor\distlib\scripts.py", line 276, in _make_script
    self._write_script(scriptnames, shebang, script, filenames, ext)
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\_vendor\distlib\scripts.py", line 212, in _write_script
    launcher = self._get_launcher('t')
  File "C:\Users\lenovo\AppData\Roaming\Python\Python36\site-packages\pip\_vendor\distlib\scripts.py", line 351, in _get_launcher
    result = finder(distlib_package).find(name).bytes
AttributeError: 'NoneType' object has no attribute 'bytes'
You are using pip version 9.0.3, however version 18.0 is available.
You should consider upgrading via the 'python -m pip install --upgrade pip' command.
```
### 然后我又搜索了一下，还有一个解决方法 `easy_install -U pip`, 我怀抱着绝望的心情尝试了一波
```
C:\Users\lenovo>easy_install -U pip
Searching for pip
Reading https://pypi.python.org/simple/pip/
E:\Python\anaconda\Anaconda3\lib\site-packages\setuptools\pep425tags.py:89: RuntimeWarning: Config variable 'Py_DEBUG' is unset, Python ABI tag may be incorrect
  warn=(impl == 'cp')):
E:\Python\anaconda\Anaconda3\lib\site-packages\setuptools\pep425tags.py:93: RuntimeWarning: Config variable 'WITH_PYMALLOC' is unset, Python ABI tag may be incorrect
  warn=(impl == 'cp')):
Downloading https://files.pythonhosted.org/packages/5f/25/e52d3f31441505a5f3af41213346e5b6c221c9e086a166f3703d2ddaf940/pip-18.0-py2.py3-none-any.whl#sha256=070e4bf493c7c2c9f6a08dd797dd3c066d64074c38e9e8a0fb4e6541f266d96c
Best match: pip 18.0
Processing pip-18.0-py2.py3-none-any.whl
Installing pip-18.0-py2.py3-none-any.whl to e:\python\anaconda\anaconda3\lib\site-packages
Adding pip 18.0 to easy-install.pth file
Installing pip-script.py script to E:\Python\anaconda\Anaconda3\Scripts
Installing pip.exe script to E:\Python\anaconda\Anaconda3\Scripts
Installing pip3-script.py script to E:\Python\anaconda\Anaconda3\Scripts
Installing pip3.exe script to E:\Python\anaconda\Anaconda3\Scripts
Installing pip3.7-script.py script to E:\Python\anaconda\Anaconda3\Scripts
Installing pip3.7.exe script to E:\Python\anaconda\Anaconda3\Scripts

Installed e:\python\anaconda\anaconda3\lib\site-packages\pip-18.0-py3.6.egg
Processing dependencies for pip
Finished processing dependencies for pip
```
喜大普奔啊！！！！竟然成功了！！！
### 竟然pip更新成功了，那我们就再试一下安装statsmodels, 于是我又操作一波`pip uninstall statsmodels`,`pip install statsmodels`, uninstall的时候并没有出问题，然而install的时候，，，
```
C:\Users\lenovo>pip install statsmodels
Collecting statsmodels
  Using cached https://files.pythonhosted.org/packages/77/2b/8ba61399b31f984c263b177c2e2547a34f0d4d972a24a51fc77c376079b0/statsmodels-0.9.0-cp36-cp36m-win_amd64.whl
Installing collected packages: statsmodels
Could not install packages due to an EnvironmentError: [WinError 5] 拒绝访问。: 'E:\\Python\\anaconda\\Anaconda3\\Lib\\site-packages\\statsmodels\\nonparametric\\linbin.cp36-win_amd64.pyd'
Consider using the `--user` option or check the permissions.
```
### emmmmm，好吧，我加--user
```
C:\Users\lenovo>pip install statsmodels --user
Collecting statsmodels
  Using cached https://files.pythonhosted.org/packages/77/2b/8ba61399b31f984c263b177c2e2547a34f0d4d972a24a51fc77c376079b0/statsmodels-0.9.0-cp36-cp36m-win_amd64.whl
Installing collected packages: statsmodels
Successfully installed statsmodels-0.9.0
```
### 嗯，成功重新下载了, 我又`import statsmodels.api as sm`
```
---------------------------------------------------------------------------
AttributeError                            Traceback (most recent call last)
<ipython-input-5-085740203b77> in <module>()
----> 1 import statsmodels.api as sm

E:\Python\anaconda\Anaconda3\lib\site-packages\statsmodels\api.py in <module>()
     33 from .graphics.gofplots import qqplot, qqplot_2samples, qqline, ProbPlot
     34 from .graphics import api as graphics
---> 35 from .stats import api as stats
     36 from .emplike import api as emplike
     37 from .duration import api as duration

E:\Python\anaconda\Anaconda3\lib\site-packages\statsmodels\stats\api.py in <module>()
     63                                                   Table,
     64                                                   StratifiedTable)
---> 65 from .mediation import Mediation

E:\Python\anaconda\Anaconda3\lib\site-packages\statsmodels\stats\mediation.py in <module>()
     20 import pandas as pd
     21 from statsmodels.graphics.utils import maybe_name_or_idx
---> 22 import statsmodels.compat.pandas as pdc  # pragma: no cover
     23 
     24 

AttributeError: module 'statsmodels' has no attribute 'compat'
```
### 。。。我暴风哭泣，忍无可忍，无可奈何，一气之下关掉浏览器。。。终于打算求助老师。。。于是我重新启动jupyter，然后。。。  
它神奇地好了！！！？？
## 于是结论就是没有什么是重启一次解决不了的，如果有，那就重启两次/狗头