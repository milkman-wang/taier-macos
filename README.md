# 三网测速 for macOS

对信通院「全球网测」（GlobalSpeed）的电信、联通、移动节点测速的原生 macOS App。

<img src="docs/screenshot.png" width="390" alt="三网测速">

- 自动识别本机线路，只测自己的运营商，按全球网测官方推荐选节点（本市优先）；也可以三网都测、指定运营商
- 弧形仪表实时显示读数，读数卡片里的曲线显示测速过程的稳定性
- 支持 IPv4 / IPv6、单线程
- 毛玻璃窗口，跟随系统浅色 / 深色
- SwiftUI 编写，macOS 14+，Apple 芯片和 Intel 通用

测速引擎是 [taier](https://github.com/milkman-wang/taier)（纯 C，同时提供 OpenWrt 版和 LuCI 界面），以子模块形式放在 `engine/`，App 内置它编译出的命令行程序，读它的 JSON 事件来驱动界面。

## 下载

从 [Releases](../../releases) 下载 `Taier-macOS.zip`，解压后把「三网测速」拖进「应用程序」。

App 只做了 ad-hoc 签名、没有经过 Apple 公证，第一次打开会被拦截：在「系统设置 → 隐私与安全性」里点「仍要打开」，或者在终端执行：

```sh
xattr -cr /Applications/Taier.app
```

## 构建

需要 Xcode 命令行工具：

```sh
git clone --recursive https://github.com/milkman-wang/taier-macos.git
cd taier-macos
sh build.sh          # 生成 build/Taier.app
```

## 说明

本项目是基于公开逆向成果的非官方工具，与中国信息通信研究院及全球网测无关，协议变更后可能失效。全球网测的控制服务器对单个 IP 限频，识别结果和推荐节点会缓存 3 天（`/tmp/taier.cache`，IPv6 为 `/tmp/taier6.cache`）。

## 许可证

[MIT](LICENSE)
