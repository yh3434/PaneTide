<p align="center"><b>简体中文</b> &nbsp;·&nbsp; <a href="guides/zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="guides/en.md">English</a> &nbsp;·&nbsp; <a href="guides/ja.md">日本語</a> &nbsp;·&nbsp; <a href="guides/ko.md">한국어</a> &nbsp;·&nbsp; <a href="guides/fr.md">Français</a> &nbsp;·&nbsp; <a href="guides/es.md">Español</a></p>

<img width="100%" alt="PaneTide · 拖动窗口，松手分屏" src="media/zh-Hans/cover.png">

<p align="center"><a href="https://panetide.pages.dev/zh-cn/">官网与分屏教程</a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/releases/download/v0.3.0/PaneTide-0.3.0-Universal.zip"><strong>↓ 下载 Mac 通用版</strong></a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/releases/tag/v0.3.0">v0.3.0</a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/releases">全部版本</a> &nbsp; · &nbsp; <a href="#license">购买与激活</a></p>

**PaneTide 是一款常驻 Mac 菜单栏的窗口管理工具。** 拖动窗口时，常用布局会出现在屏幕边缘。把指针移到想要的位置，预览合适就松手。习惯键盘的人也可以直接用快捷键。

**macOS 13 及以上 · Intel 和 Apple 芯片 · 免费试用 7 天 · 6 元买断一台 Mac**

## 左边读资料，右边记笔记

![先将资料窗口铺到左侧三分之二，再按住 Shift 把笔记放到右侧三分之一](media/zh-Hans/split.gif)

拖住第一个窗口的标题栏，移到「左侧 ⅔」后松手。再拖动第二个窗口，按住 **Shift** 选同一格，预览就会切换到剩下的右侧 ⅓。放错了，按 **⌃⌥Z** 撤销。

## 从常用布局到自己的工作区

- **16 种预设。** 左右分屏、四角、分栏、居中、铺满。点星标决定哪些布局出现在拖动面板里。
- **临时网格。** 用鼠标框出窗口范围，需要时保存为布局。每个方向最多 24 格，边距和窗口间距可调。
- **多屏切换。** 给不同显示器设置自己的常用布局，把当前窗口移到上一屏、下一屏，或找回移到屏幕外的窗口。
- **可撤销，也可恢复原位。** 本次运行最多保留 50 次排列。布局和快捷键可以导入导出。
- **七种语言。** 默认跟随系统，在「通用 → 界面语言」或左下角地球图标处切换。

<p align="center"><a href="media/zh-Hans/layout.png"><img width="63%" alt="布局库" src="media/zh-Hans/layout.png"></a> &nbsp; <a href="media/zh-Hans/menu.png"><img width="33%" alt="菜单栏" src="media/zh-Hans/menu.png"></a></p>

[布局库](media/zh-Hans/layout.png)  ·  [菜单栏](media/zh-Hans/menu.png)  ·  [布局编辑器](media/zh-Hans/editor.png)  ·  [临时网格](media/zh-Hans/quick.png)  ·  [深色模式](media/zh-Hans/dark.png)

## 常用快捷键

- **⌃⌥ ←  /  ⌃⌥ →**　左半屏 / 右半屏
- **⌃⌥ ↑  /  ⌃⌥ ↓**　铺满 / 居中
- **⌃⌥ Return**　搜索布局，方向键选择，回车确认
- **⌃⌥ G**　打开临时网格
- **⌃⌥ Z**　撤销上一次排列

## 下载与安装

| 下载文件 | 用途 |
| --- | --- |
| [**PaneTide-0.3.0-Universal.zip**](https://github.com/yh3434/PaneTide/releases/download/v0.3.0/PaneTide-0.3.0-Universal.zip) | 2.08 MiB · 两种芯片都选这一个 |
| [SHA256SUMS.txt](https://github.com/yh3434/PaneTide/releases/download/v0.3.0/SHA256SUMS.txt) | 可选，用来核对下载是否完整 |

GitHub 自动生成的 **Source code** 只包含本页文档和演示素材。要安装软件，请下载上表第一个 ZIP。

> [!IMPORTANT]
> 0.3.0 使用本地临时签名，尚未经过 Apple 公证。macOS 可能阻止首次打开。请先确认来源和校验结果，再按苹果的安全说明决定是否打开。若系统报告恶意软件或文件损坏，请停止安装。 [Apple Support](https://support.apple.com/zh-cn/102445)

1. 解压后把 **PaneTide.app** 移入「应用程序」。升级时先退出旧版，在同一路径替换，然后打开。
2. 在「系统设置 → 隐私与安全性」按提示允许 PaneTide 控制窗口。Ventura 中叫「辅助功能」，较新系统名称可能不同。排窗无需录屏权限。
3. 在「我的布局」里拖动练习窗，或试着给一个普通窗口分屏。以后从菜单栏图标打开设置。

<details>
<summary>如何核对 SHA-256？</summary>

把上面两个文件原名保存到「下载」文件夹，在终端运行下面两行。应显示 `OK`。若不匹配，请停止安装。

```sh
cd ~/Downloads
shasum -a 256 -c SHA256SUMS.txt
```

</details>

<a id="license"></a>

## 购买与激活

从首次获得窗口控制权限时开始试用 7 天。无需绑卡，到期不会扣费。到期后停止排窗，原布局和快捷键设置保留。

1. 进入 **PaneTide → 购买与激活**，点「写邮件」，也可以点「复制购买信息」，将整段内容发到软件内显示的邮箱。
2. 购买信息包含这台 Mac 的专用设备码。按回信付款 **¥6**，卖家核实后会人工回复激活码。
3. 粘贴完整激活码，点「激活」。一份授权供一台 Mac 永久使用，激活后可以离线排窗。

## 常见问题

**开关已经打开，为什么还在等待授权？** 先重开 PaneTide。若仍无效，在「通用」点「显示应用」，退出后仅移除 PaneTide 的旧权限条目，点「+」选回刚才那一份，重新打开。

**重装、丢码或换机怎么办？** 同机设备码不变时可重用原码。已激活的应用中可以复制激活码。丢码、更换主板或换机时，从「购买与激活」申请人工补发，保留原订单或购买邮件。

**为什么某些窗口不能铺满？** 先退出系统全屏模式。部分对话框、固定尺寸窗口或有最小尺寸限制的应用无法按预览缩放。

**隐私与反馈。** 布局、授权和撤销记录留在本机。购买邮件由你确认发送，不含原始硬件标识。单窗截图仅在主动使用时需要额外权限。公开反馈时请勿提交设备码、激活码、订单信息或邮箱。

---

<p align="center"><a href="https://github.com/yh3434/PaneTide/releases">全部版本</a> &nbsp; · &nbsp; <a href="https://github.com/yh3434/PaneTide/issues">反馈问题</a></p>
