# PenVibe 分享体验版

把词典笔变成电脑的无线语音键盘。按住说话，松开看预览，也能在笔上写小笔记。

**[下载 Windows x64 分享版](https://github.com/FuckLua/PenVibe-Share/releases/download/v2.8.0-share.6/PenVibe-Share-Windows-x64.zip)** · [反馈问题](https://github.com/FuckLua/PenVibe-Share/issues)

只需下载 PenVibe-Share-Windows-x64.zip。第三方源码包和 GitHub 自动生成的 Source code 都不是安装包。

## 使用条件

仅适配有道词典笔 3 的 Cherry_V0 批次、指定原厂 2.8.0 主程序和 Windows x64。非官方改造，限本人有权调试的设备。首次连接需要 USB 数据线、设备调试授权及同一可信局域网。首次配对流程已做模拟测试，尚未在第二支全新原厂笔上验证。程序未签名，请核对 SHA-256，遵守本机安全策略。

## 如何开启 USB 调试

在自己的有道词典笔 3 上打开「设置 → 关于 → 法律监管」，连续轻点页面下方的 **3C 标识约 20 次**。看到「adb调试已经启用」就停，按下方步骤配对。仅授权自己的电脑，配对完成后可关闭 USB 调试。

找不到该入口或没有调试权限，请停止操作。[三代词典笔社区操作参考](https://github.com/orgs/PenUniverse/discussions/184)

## 怎么用

1. 完整解压，打开 PenVibe 文件夹，阅读《使用前请读.txt》。双击「开始使用.bat」，按提示检查依赖。选 1 安装语音和配对工具，选 2 加装可选网页编程和预览工具，安装需要联网。
2. 按提示用 USB 配对。遇到设备不符、已有其他版本或权限不足请停止，保留报错。
3. 在电脑记事本里点一下，按住笔上的说话键说一句话，松开核对预览和电脑输入。回车可能直接发送消息。笔重启后需要重新接 USB 恢复服务。

听写在电脑本地完成。可选编程功能需要自己的 Codex 账号和额度，主动提交的内容会发到相应服务。反馈请注明设备批次、系统版本和出错步骤，勿上传配对文件、密钥、个人笔记或使用后的整个目录。

本仓库提供体验版下载。第三方授权见安装包内的 licenses 和各组件目录。[Debian 依赖对应源码](https://github.com/FuckLua/PenVibe-Share/releases/download/v2.8.0-share.6/ThirdParty-Sources.zip) 随同一版本提供，笔端拼音辅助程序源码及构建说明在 licenses/libime 内。

## SHA-256

~~~text
71f4295bc0ed9ceda33754f9df240495aa7722bae9ff68c28fff2c1171feea70  PenVibe-Share-Windows-x64.zip
2b12e0ae200dbf5a2bd37973956209de3ae4acb8c14aae6cde749262e0cc0d11  ThirdParty-Sources.zip
~~~
