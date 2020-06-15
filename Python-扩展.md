1. psyco
脚本的执行效率多少有点差强人意，虽然优化起来并不是难事，但如果有简单的方法，近乎不用修改源代码，那当然值得去关注一下。psyco 的神奇在于它只需要在代码的入口处调用短短两行代码，性能就能提升 40% 或更多，真可谓是立竿见影！

如果你的客户觉得你的程序有点慢，敬请不要急着去优化代码，psyco 或许能让他立即改变看法。psyco 堪称 Python 的 jit，有许多潜力可以挖掘，如果剩下来给你优化性能的时间已经不多，请马上去阅读它的手册，有许多招儿轻松优化性能。

2. virtualenv 独立Python环境管理
文档： http://virtualenvwrapper.readthedocs.org/en/latest/
virtualenv 是一个创建Python独立环境的包，virtualenvwrapper 使得virtualenv变得更好用
# 安装:
(sudo) pip install virtualenv virtualenvwrapper
# 修改.bash_profile 或 .zshrc（如果你用 zsh 的话），添加以下语句
export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/workspace
source /usr/local/bin/virtualenvwrapper.sh
mkvirtualenv ENV：创建运行环境ENV
rmvirtualenv ENV：删除运行环境ENV
mkproject mic：创建mic项目和运行环境mic
mktmpenv：创建临时运行环境
workon bsp: 工作在bsp运行环境
lsvirtualenv: 列出可用的运行环境
lssitepackages: 列出当前环境安装了的包
创建的环境是独立的，互不干扰，无需sudo权限即可使用 pip 来进行包的管理。



Tkinter 8.5 API
https://anzeljg.github.io/rin2/book2/2405/docs/tkinter/index.html

Tkinter blog
https://blog.csdn.net/sinat_41104353/article/details/79307111

Python API
https://docs.python.org/3/contents.html

python进阶（待读）
http://www.coolpython.net/python_senior/miny_pro/cpu_speed.html

Python - 100天从新手到大师
https://github.com/jackfrued/Python-100-Days