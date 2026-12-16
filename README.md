# QR Lens

**简体中文** · [English](README.en.md)　｜　[隐私政策](PRIVACY.md) · [反馈问题](https://github.com/YH-continuing/qr-lens/issues)

<a href="https://microsoftedge.microsoft.com/addons/detail/gmkhaiblocjonfoecadbbppnemgndnpp"><img src="docs/edge-zh-CN.png" alt="从 Microsoft Edge 获取 QR Lens" height="52"></a>

Edge 商店版自动更新，无需开发者模式 · [手动安装 ZIP](#安装与更新)

![QR Lens 中文弹窗，支持框选、拖放和粘贴图片](docs/zh-CN-banner.png)

在电脑上看到二维码？按 **Alt + Shift + Q**，框住二维码，松开鼠标。链接会在新标签页打开，普通文本会尝试自动复制。支持 Chrome 和 Microsoft Edge，界面随浏览器语言切换。

> [!IMPORTANT]
> HTTP 和 HTTPS 链接会直接打开，请只扫描可信来源。文本可能覆盖当前剪贴板。

## 选一种扫码方式

| 二维码在哪儿 | 怎么扫 |
| --- | --- |
| 网页上的独立图片 | 右键点击图片，选择「识别二维码」 |
| 海报、视频画面或页面的一角 | 按 **Alt + Shift + Q**，也可点弹窗里的「区域截屏识别」。按 Esc 取消 |
| 已截好的图或本地文件 | 打开弹窗，按 **Ctrl + V** 粘贴，也可以拖入或选择图片 |

![框选示例，完整框住二维码并留出四周空白](docs/zh-CN-02.png)

## 安装与更新

### Microsoft Edge（推荐）

用 Edge 打开 [QR Lens 商店页](https://microsoftedge.microsoft.com/addons/detail/gmkhaiblocjonfoecadbbppnemgndnpp)，点击「获取」并确认添加扩展。安装后，打开工具栏的扩展菜单，将 QR Lens 固定到工具栏，方便随时粘贴图片。

如果已安装开发版，建议先在 `edge://extensions` 中停用旧副本，避免右键菜单重复或快捷键冲突。

### Chrome 或 Edge 手动安装（ZIP）

1. 从 [Releases](https://github.com/YH-continuing/qr-lens/releases/latest) 的 **Assets** 下载以 qr-lens-v 开头的 ZIP，解压到固定文件夹。
2. 打开 Chrome 的 `chrome://extensions` 或 Edge 的 `edge://extensions`，开启「开发者模式」。
3. 点击「加载已解压的扩展程序」，选择直接包含 `manifest.json` 的目录。把 QR Lens 固定到工具栏，方便粘贴截图。

手动安装的版本需要手动更新。把新版解压到原来的扩展目录，在扩展管理页点击「重新加载」，再刷新已打开的网页。

## 扫不出来？

- **图片太小或模糊**　优先试试右键读取原图。框选时保留二维码周围的留白。v1.1.0 也会尝试识别深色背景上的浅色二维码。
- **浏览器内置页面或扩展商店无法框选**　用系统工具截图，打开弹窗粘贴。
- **快捷键冲突**　在 `chrome://extensions/shortcuts` 或 `edge://extensions/shortcuts` 重新绑定。

## 本地解码与权限

QR Lens 使用随包提供的 jsQR 在本机解码，不保存扫码历史。右键识别可能重新请求原图，浏览器可能携带对应站点的 Cookie。打开链接会访问目标网站。详见[隐私政策](PRIVACY.md)。

| 权限 | 使用场景 |
| --- | --- |
| `activeTab` | 截取当前标签页可见区域，在本机裁剪 |
| `contextMenus` | 在图片右键菜单中添加识别入口 |
| `scripting` | 按需显示选框、结果提示并定位图片 |
| `<all_urls>` | 获取用户选中的原图，包括托管在其他域名上的图片 |

## 开发

克隆仓库，直接加载根目录即可，无需构建。后台解码与调度位于 [background.js](background.js)，选区和网页提示位于 [content.js](content.js)，工具栏界面位于 [popup/](popup/)。更新文案时请同步 [中文](_locales/zh_CN/messages.json) 和 [英文](_locales/en/messages.json) 消息文件。

项目代码采用 MIT 许可。内置 [jsQR 1.4.0](https://github.com/cozmo/jsQR) 采用 [Apache-2.0](jsQR-LICENSE.txt) 许可。
