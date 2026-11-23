1. 打开 https://github.com/dukelec/cdbus_gui/releases 页面，下载顶部的 cdbus_gui_vX.X_win64.zip，解压后双击 `cdbus_gui.bat` 运行后台程序（正常会打开一个黑色的命令行窗口）。

（仅支持 Windows 10 及以上的 64 位系统。）

（如果有安装 python，也可以直接在源码目录执行 main.py 脚本，建议带 -d 参数。）


2. 然后按照提示在浏览器中打开 http://localhost:8910 网址（请使用主流浏览器）。

3. 输入对应的 COM 口，然后点右侧的 打开 / Open 按钮，确保状态显示 在线 / Online  
（或者输入 vid pid 等任意可以匹配的字符串）

![Screenshot_2025-05-29_18-51-10](https://github.com/user-attachments/assets/8828a154-7cf8-4f2d-9851-a71ad5feeded)

然后在下面列表随便输入一个名称，下拉框选择目标板子的配置文件，然后点右侧的 打开窗口 / Open Window 按钮。  
（一般板子默认 id 为 fe，如果不是默认 id，只要改 fe 为其它即可，前面 `00:00:` 不改。）

（如果您的操作系统或浏览器当前语言是中文，则软件会自动显示中文界面。）

4. 在打开的页面，便可以读写寄存器和其它操作：

![Screenshot_2025-05-29_18-48-40](https://github.com/user-attachments/assets/95685685-e7a6-4c42-beb6-fbd36e1d92e9)

