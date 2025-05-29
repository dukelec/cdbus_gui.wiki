1. 使用下面的 git 命令下载 cdbus_gui 软件，不带 `--recursive` 参数会漏下载 pycdnet 子目录的内容。

`git clone --recursive https://github.com/dukelec/cdbus_gui.git`

也可以在网页上打包下载 cdbus_gui 项目，另外再通过网页下载 pycdnet 项目，手动把下载的 pycdnet 替换掉 cdbus_gui 目录下的同名空目录。

之所以这么繁琐，是因为 github 有毛病，网页下载不知道自动把子库也打包下载。

2. 没有安装 python 的话，需要安装一下，然后通过 pip 命令安装依赖包。

要确保安装 python 3.8 以上版本，下载地址： https://www.python.org/downloads/

安装 python 时，要勾选添加到环境变量。

python 安装好后，打开 windows cmd 窗口（非 python 窗口），输入以下命令安装依赖库：

`pip install pythoncrc json5 websockets pyserial u-msgpack-python aiohttp IntelHex`

![Screenshot_2024-09-23_13-10-51](https://github.com/user-attachments/assets/73d6c486-9916-45f2-962b-c1ac79749142)


3. 打开下载好的 cdbus_gui 目录：

![1](https://github.com/user-attachments/assets/6aa07903-8a2b-4b59-94da-dea5e709721a)

4. 在路径输入框输入 cmd 然后敲回车：

![2](https://github.com/user-attachments/assets/fc4bc6a1-c491-454c-99f2-19b231a4e81e)

5. 在弹出的命令行窗口执行以下命令，然后敲回车：

`python main.py -v`

![3](https://github.com/user-attachments/assets/0773dd22-cab9-4ef5-a9b3-c9630f886db7)

6. 然后按照提示在浏览器中打开 http://localhost:8910 网址（请使用主流浏览器）。

7. 输入对应的 COM 口，然后点右侧的 打开 / Open 按钮，确保状态显示 在线 / Online  
（或者输入 vid pid 等任意可以匹配的字符串）

![Screenshot_2025-05-29_18-51-10](https://github.com/user-attachments/assets/8828a154-7cf8-4f2d-9851-a71ad5feeded)

然后在下面列表随便输入一个名称，下拉框选择目标板子的配置文件，然后点右侧的 打开窗口 / Open Window 按钮。  
（一般板子默认 id 为 fe，如果不是默认 id，只要改 fe 为其它即可，前面 `00:00:` 不改。）

（如果您的操作系统或浏览器当前语言是中文，则软件会自动显示中文界面。）

8. 在打开的页面，便可以读写寄存器和其它操作：

![Screenshot_2025-05-29_18-48-40](https://github.com/user-attachments/assets/95685685-e7a6-4c42-beb6-fbd36e1d92e9)

