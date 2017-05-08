欢迎阅读 **The hosts FAQ** 。请使用浏览器的搜索功能（一般是 <kbd>Ctrl</kbd> + <kbd>F</kbd> ）搜索您正在寻找的问题解决方案。

如果 FAQ 没有涉及到的问题，请在 [Issues](https://github.com/taoste/taoste.github.io/issues) 页面搜索是否有相关问题，如果都尝试过也没有找到解决方案，请开启一个 [New issue](https://github.com/taoste/taoste.github.io/issues/new) 反馈问题。

------------------

### 为什么 hosts 无法播放 YouTube 视频？
由于 Youtube 的 SN 编码域名（[编码规则](https://github.com/lennylxx/ipv6-hosts/wiki/YouTube#4-sn-%E7%BC%96%E7%A0%81%E5%9C%B0%E5%9D%80)）为固定 IP，并且这些 IP 基本已被封锁殆尽，因此即使能打开 Youtube 首页，也无法加载其中的视频。

### 为什么访问 Google 显示连接重置？
  - 请确认使用 https 方式访问 Google, 如: https://www.google.com/ncr

### 为什么 Github 有时打开缓慢甚至打不开？
由于 Github 仅有 192.30.252.0/22 段IP 详见: https://help.github.com/articles/github-s-ip-addresses/ 且CDN服务器也仅有 151.101.xxx.xxx  段 均为美国IP 不同地区不同ISP情况不同 所以无法完美解决此问题

## 当我下载 hosts 并打开后，文件显得很乱/规则都在一行？

在 Windows 平台，请使用**除**记事本**以外**的文本编辑器修改 hosts，如 [Notepad++](https://notepad-plus-plus.org/)。


### 无法观看 Youtube 视频的解决方案？

- 可以访问在线视频转码网站，下载相关 YouTube 视频，如：
  - http://convert2mp3.net/en/index.php
  - https://www.onlinevideoconverter.com/video-converter

  > 注意:   
  > mp4 格式可能需要使用代理下载。

### 为什么在移动设备上使用 hosts 时出错？

详见链接：[为什么不推荐在移动设备上使用hosts？](https://github.com/taoste/taoste.github.io/wiki/The-hosts-FAQ/%E4%B8%BA%E4%BB%80%E4%B9%88%E4%B8%8D%E6%8E%A8%E8%8D%90%E5%9C%A8%E7%A7%BB%E5%8A%A8%E8%AE%BE%E5%A4%87%E4%B8%8A%E4%BD%BF%E7%94%A8hosts%EF%BC%9F)
