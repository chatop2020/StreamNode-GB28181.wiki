# 编译要求
## 操作系统要求
- 你的操作系统必须支持.net core 3.1 (下载地址：https://dotnet.microsoft.com/download/dotnet-core/3.1)根据自己的操作系统下载不同的.net core3.1安装包
- 如果你是Windows操作系统，必须安装.net framework4.0及以上(下载地址：https://dotnet.microsoft.com/download/dotnet-framework/net40)，可以选择4.7.1
  进行安装，由于Windows操作系统下，有一个性能组件(WindowsNetworkStaCli)采用了.net framework4.0进行开发的，所以必须安装这个运行库才能运行，正常的话Windows10操作系统已经是自带.net framework4.0运行库的，可以不用安装(阉割版windows10就不是太好说了)。
- 如果你是Windows以外的操作系统，建议在安装.net core 3.1的基础上另外安装Mono运行环境(下载地址：https://www.mono-project.com/download/stable/)，根据自己的操作系统选择下载并安装Mono SDK,这个可能有助于在非Windows操作系统下编译性能组件WindowsNetworkStaCli。
- 拥有双核以上CPU
- 拥有2G以上内存
## 编译方法
### 克隆原码(Windows下安装gitbash,其他操作系统安装git工具)
~~~shell
git clone https://github.com/chatop2020/StreamNode-GB28181.git
cd Str
~~~
