## 0. 前期准备
1. 安装较新版本的 [Windows](https://www.microsoft.com/zh-cn/software-download) & [Visual Studio](https://visualstudio.microsoft.com/zh-hans/downloads/) & [.Net8 开发环境](https://dotnet.microsoft.com/zh-cn/download/dotnet/8.0) 并适当配置
2. 参考 [Sheas Dop Archive](https://github.com/SpaceTimee/Sheas-Dop/wiki/Sheas-Dop-Archive) 下载较新版本的所需文件
3. 克隆本项目

## 1. 填充 Dopping-Clash.exe 及其配置文件
1. 将下载的 Mihomo (mihomo-windows-amd64.zip) 解压
2. 将解压得到的 mihomo-windows-amd64.exe 重命名为 Dopping-Clash.exe
3. 将 Dopping-Clash.exe，config.yaml 和 Country.mmdb 配置文件放置在 Sheas-Dop.exe 的生成目录下

## 2. 获取 Sheas-Core.dll & Ona-Core.dll
1. 下载克隆文件对应版本的 Sheas Dop Setup.exe 并运行
2. 在安装目录下找到 Sheas-Core.dll 和 Ona-Core.dll
3. 在 Sheas-Dop 项目的依赖项中引用这些文件

## 3. 构建 Sheas-Dop.exe
1. 还原 Sheas-Dop 项目所需的 Nuget 包
2. 编译 Sheas-Dop 项目并生成即可