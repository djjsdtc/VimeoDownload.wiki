# GUI 版本使用

GUI 版本的界面如下图所示。

![](https://github.com/djjsdtc/VimeoDownload/blob/master/DocImages/gui.png)

界面主要分为源和目标设置区、格式选择区、参数设置区和进度输出区四个部分。

## GUI 快速入门

最简易的操作流程为：

1. 将 master.json 文件的地址粘贴到 Source 文本框中，并在 Output file name 文本框中设置好输出文件名；

2. 单击 Fetch 按钮，视频信息下载完成后在 Video Format 和 Audio Format 下拉框中选择合适的音视频格式（默认会填入清晰度最高的格式），然后单击 Download 按钮等待下载完毕即可。

## GUI 高级设置

### 设置输出目录

下载的文件（包括下载过程中产生的音视频分段临时文件）存放在 Output path 文本框指定的目录中，可以单击右侧的 Browse 按钮改变该目录。该文本框的内容不可编辑，只能通过浏览文件夹对话框进行修改。

### 设置文件合并

取消勾选 Merger output file using 复选框可设置不合并音视频分段。如果合并音视频分段（勾选），则可以设置使用的外部音视频合并程序。具体设置说明请参考命令行参数 [--no-merge](https://github.com/djjsdtc/VimeoDownload/wiki/Command-line-arguments#--no-merge) 和 [--merger](https://github.com/djjsdtc/VimeoDownload/wiki/Command-line-arguments#--merger) 的解释。

### 设置代理

在 Proxy 部分可以设置代理。具体设置说明请参考命令行参数 [--proxy](https://github.com/djjsdtc/VimeoDownload/wiki/Command-line-arguments#--proxy) 的解释。

### 其他网络设置

* Timeout 文本框中可以设置超时时间，请参见 [--timeout](https://github.com/djjsdtc/VimeoDownload/wiki/Command-line-arguments#--timeout)；
* Thread number 文本框中可以设置下载线程数，请参见 [--threads](https://github.com/djjsdtc/VimeoDownload/wiki/Command-line-arguments#--threads)；
* Retry time 文本框中可以设置失败重试的次数，请参见 [--retry](https://github.com/djjsdtc/VimeoDownload/wiki/Command-line-arguments#--retry)。

### 保存和载入设置

考虑到同一台机器的网络环境在较长时期内不会发生大的变动，为避免每次下载前都重新配置网络参数， VimeoDownloadGUI 可以将当前的配置保存到程序路径中的 `VimeoDownloadGUI.exe.config` 文件中。在您配置好所有项目后可单击 Save settings 按钮写入设置，下次启动程序时程序将读取该文件中的已有配置并自动填入。

保存的设置内容包括 Output path、Merge output file using（以及合并程序名称）、Thread number、Proxy、Timeout 和 Retry time。保存设置时请确保您对 `VimeoDownloadGUI.exe.config` 文件有写权限（如[常见问题](https://github.com/djjsdtc/VimeoDownload/wiki/FAQ)中所述）。

您也可以手工编辑存储在 `VimeoDownloadGUI.exe.config` 文件中的设置，这些设置存放于 `<appSettings>` 这一节中，示例如下：

``` xml
<appSettings>
  <add key="RetryTime" value="3" />
  <add key="MergeOutput" value="True" />
  <add key="Proxy" value="system" />
  <add key="OutputPath" value="D:\VimeoDownloadGUI" />
  <add key="ThreadNumber" value="4" />
  <add key="Timeout" value="60" />
  <add key="Merger" value="ffmpeg" />
</appSettings>
```