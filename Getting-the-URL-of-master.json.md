# 获取 master.json 地址

VimeoDownload 的输入是 Vimeo 视频或被 Vimeo 托管的视频的元数据文件，该文件的文件名为 master.json。以下演示如何获取该文件的 URL。

1. 进入视频的播放页面。

2. 按 `F12` （部分浏览器可能为 `Ctrl + Shift + I`）打开浏览器的开发者工具界面；如果没有键盘，可以右击网页然后选择“检查元素”打开开发者工具。

3. 在开发者工具中转到 Network 标签，然后刷新页面。

4. 从数据流中找到 master.json 条目，此时的开发者工具界面应该会如下图所示：

![](https://github.com/djjsdtc/VimeoDownload/blob/master/DocImages/master-json.png)

> 提示：  
(1) 在开发者工具 Network 标签的 Filter 文本框里输入 `master.json` 有助于快速筛选出所需要的条目。  
(2) 如果页面加载完毕后还没有见到 master.json 条目，请尝试将鼠标指针划过视频画面部分，或直接播放视频。

5. 右击该条目，选择 Copy > Copy link address 即可将 master.json 的 URL 复制到剪贴板中。该 URL 即为 VimeoDownload 的输入地址。

> 提示：也可以单击该条目弹出如图所示的详细信息面板，然后复制 Headers 标签中的 Request URL 部分的地址。