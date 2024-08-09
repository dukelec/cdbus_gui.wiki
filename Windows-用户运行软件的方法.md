1. 使用 readme 提供的 git 命令下载 cdbus_gui, 使用普通 git 命令下载会漏下载 pycdnet 子目录的内容。

也可以在网页上打包下载 cdbus_gui 项目，另外再通过网页下载 pycdnet 项目，手动把下载的 pycdnet 替换掉 cdbus_gui 目录下的同名空目录。

之所以这么繁琐，是因为 github 有毛病，网页下载不知道自动把子库也打包下载。

2. 没有安装 python 的话，需要安装一下，然后通过 pip 命令安装依赖包（具体命令见 readme 描述）。

3. 打开下载好的 cdbus_gui 目录：

![1](https://github.com/user-attachments/assets/6aa07903-8a2b-4b59-94da-dea5e709721a)

4. 在路径输入框输入 cmd 然后敲回车：

![2](https://github.com/user-attachments/assets/fc4bc6a1-c491-454c-99f2-19b231a4e81e)

5. 在弹出的命令行窗口执行以下命令，然后敲回车：

![3](https://github.com/user-attachments/assets/0773dd22-cab9-4ef5-a9b3-c9630f886db7)

6. 然后按照提示在浏览器中打开 http://localhost:8910 网址即可。