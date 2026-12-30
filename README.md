# pill for macOS

pill 是一款支持 SSH、SFTP、RDP 和 VNC 的 macOS 客户端。界面支持简体中文和英文。

**0.24.0 预览版 · 构建 41** 适用于搭载 Apple 芯片的 Mac，需 macOS 14 或更高版本。

## Tailscale 设备与连接

- 点击侧栏的网络图标即可查看设备。新建 SSH、SFTP、RDP 或 VNC 连接时，也可从地址栏旁的设备列表直接填入 IP。
- 自动模式优先使用系统 Tailscale。系统客户端不可用时，可手动启动内置 tsnet 节点，首次使用需在浏览器中授权。
- 切换至普通网络模式可关闭设备发现。已有内置连接会继续运行，最后一个连接结束后，停用的辅助进程会退出。

## 安装

[下载 pill-0.24.0-macOS-arm64.dmg](https://github.com/JiyuPan/pill-release/releases/download/v0.24.0/pill-0.24.0-macOS-arm64.dmg)，打开磁盘映像，将 pill 拖到 Applications。升级前请先保存工作并退出正在运行的 pill。

本版使用临时签名（ad hoc），未经 Apple 公证，macOS 可能阻止首次打开。

SHA-256  
`d4b43fdd2dc1e104fc946196dcdddfa38f18396094ffeff0d31b583a92817926`

磁盘映像内附 vnc-view 的对应源码、构建说明与 GPLv3 许可。该许可适用范围见映像内的 vnc-view-NOTICE.txt。

[查看全部版本](https://github.com/JiyuPan/pill-release/releases)
