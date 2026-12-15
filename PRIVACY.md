# QR Lens 隐私政策

[English](#qr-lens-privacy-policy)

适用于 QR Lens 1.0.0 和 1.1.0 的 Chrome 和 Microsoft Edge 扩展。更新日期为 2026 年 12 月 15 日。

QR Lens 由 YH-continuing 维护，用于识别用户主动选择的二维码。无需注册账号。开发者不接收或保存用户的图片、截图、浏览记录或识别结果，不出售这些数据，也不将其用于广告、分析或模型训练。

## 识别时会处理什么

- **右键图片**时，扩展读取所选图片的网址及其页面位置，可能向原图片服务器重新请求图片。浏览器可能按自身规则随请求发送该站点的 Cookie 等凭据。服务器可收到 IP 地址、所请求的路径等常规请求信息。读取失败时，扩展可能使用当前可见区域的截图裁剪出图片。
- **框选识别**时，浏览器截取当前标签页可见区域，可能包含选框以外的页面内容。扩展在本机内存中裁剪，只对选定区域解码。
- **选择、拖入或粘贴图片**时，扩展读取你提供的图片，不会持续监控剪贴板。解码库随扩展打包，图片和截图无需上传至解码服务。

## 识别后会发生什么

以 HTTP 或 HTTPS 开头的链接会自动在新标签页打开，无需再次确认。目标网站会收到正常访问请求，包括网址中携带的参数，并按其自身政策处理数据。请只扫描来源可信的二维码。

普通文本会尝试自动写入系统剪贴板，可能覆盖原有内容。扩展可能在当前网页内显示结果提示，网页脚本有可能读取提示中的内容。请避免在不受信任的网页上识别含有敏感信息的二维码。

扩展不建立扫码历史，也不将图片或结果写入扩展的持久化存储。结果可暂时保留在弹窗或网页提示中。浏览器历史记录、缓存、系统剪贴板历史或同步功能可能另行保留相关内容，可通过对应浏览器或系统设置清除或管理。

## 选择和联系

你可以在浏览器的扩展管理页限制站点访问、禁用或卸载扩展。限制访问可能影响右键识别和区域截屏。政策变更会在本页更新。

如有问题，请通过 [QR Lens 项目反馈页](https://github.com/YH-continuing/qr-lens/issues) 联系维护者。该页面公开，请勿提交私人图片、二维码或敏感信息。

## QR Lens Privacy Policy

Updated December 15, 2026. Applies to QR Lens 1.0.0 and 1.1.0 for Chrome and Microsoft Edge.

QR Lens is maintained by YH-continuing. It processes images you choose to scan. No account is required. The developer does not receive, store, sell or use your images, screenshots, browsing history or scan results for advertising, analytics or model training.

### During a scan

- When you right-click an image, the extension uses its URL and page position. It may request the original image from its host. The browser may include cookies for that host. The host receives ordinary request information such as your IP address and the requested path. If the image cannot be loaded, the extension may crop a screenshot of the visible tab.
- For an area scan, the browser captures the visible part of the tab, which can include content outside your selection. The extension crops it in memory and decodes only the selection.
- When you choose, drop or paste an image, the extension reads the image you provide. It does not continuously monitor the clipboard. Decoding runs on the device with the bundled library. Images and screenshots are not uploaded to a decoding service.

### After a scan

HTTP and HTTPS links open automatically without a confirmation prompt. The destination receives the normal web request, including URL parameters, and applies its own privacy policy. Scan only codes you trust.

Plain text may replace your clipboard contents. For page scans, results can appear in a notification on the current page, where page scripts may read them. Avoid scanning sensitive codes on untrusted sites. In version 1.1.0, scans initiated with a local file or pasted image display results in the popup without sending them to the page.

QR Lens keeps no scan history and does not persist images or results in extension storage. Results may remain temporarily in the popup or on the page. Browser history, cache, system clipboard history and sync features may retain data separately. Manage those through your browser or operating system.

### Your choices

Limit site access, disable or remove the extension from your browser's extensions page. Restrictions may affect image and area scans. Policy updates will appear here. Contact the maintainer through [GitHub Issues](https://github.com/YH-continuing/qr-lens/issues). Issues are public, so please omit private images, QR codes and personal information.
