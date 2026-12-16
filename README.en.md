# QR Lens

[简体中文](README.md) · **English**　｜　[Privacy](PRIVACY.md#qr-lens-privacy-policy) · [Report an issue](https://github.com/YH-continuing/qr-lens/issues)

<a href="https://microsoftedge.microsoft.com/addons/detail/gmkhaiblocjonfoecadbbppnemgndnpp"><img src="docs/edge-en.png" alt="Get QR Lens from Microsoft Edge" height="52"></a>

Automatic updates in Edge · [Manual ZIP installation](#install-and-update)

![QR Lens popup with area selection, drag and drop, and paste options](docs/en-US-banner.png)

See a QR code on your computer? Press **Alt + Shift + Q**, drag around the code and release. QR Lens opens web links in a new tab and tries to copy plain text. It works in Chrome and Microsoft Edge, with English and Simplified Chinese interfaces.

> [!IMPORTANT]
> HTTP and HTTPS links open automatically. Only scan codes you trust. Text results can replace your clipboard contents.

## Three ways to scan

| Where is the code? | What to do |
| --- | --- |
| In a web image | Right-click the image and choose **Scan QR code**. |
| On a poster, in a video frame or anywhere on a page | Press **Alt + Shift + Q** or choose **Scan an area**. Press Esc to cancel. |
| In a screenshot or local file | Open the popup and press **Ctrl + V**, drag an image in or select **Choose image**. |

![Drag around the whole code and leave a little space on each side](docs/en-US-02.png)

## Install and update

### Microsoft Edge (recommended)

Open [QR Lens on Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/gmkhaiblocjonfoecadbbppnemgndnpp) in Edge, select **Get**, then confirm **Add extension**. Pin QR Lens from the Extensions menu for quick access to the popup.

If you already use an unpacked copy, disable it at `edge://extensions` to avoid duplicate context menus and shortcut conflicts.

### Manual installation for Chrome or Edge (ZIP)

1. Open the [latest release](https://github.com/YH-continuing/qr-lens/releases/latest). Under **Assets**, download the ZIP starting with qr-lens-v and extract it to a permanent folder.
2. Open `chrome://extensions` in Chrome or `edge://extensions` in Edge. Turn on **Developer mode**.
3. Choose **Load unpacked** and select the folder containing `manifest.json`. Pin QR Lens to the toolbar for quick access.

To update a manual installation, extract the new files into the same folder, click **Reload** on the extension card and refresh open pages.

## Troubleshooting

- **Small or blurry code?** Right-click the image to try the original resolution. Include the quiet zone around the code when selecting an area. Version 1.1.0 also tries light codes on dark backgrounds.
- **Restricted page?** Browser settings and extension stores can block selection. Take a screenshot with your operating system and paste it into the popup.
- **Shortcut already taken?** Reassign it at `chrome://extensions/shortcuts` or `edge://extensions/shortcuts`.

## Privacy and permissions

The bundled jsQR library decodes images on your device. QR Lens keeps no scan history. Fetching an original image may include cookies for its host. Opening a link contacts the destination website. Read the [privacy policy](PRIVACY.md#qr-lens-privacy-policy).

| Permission | Purpose |
| --- | --- |
| `activeTab` | Capture the visible tab and crop the selected area locally. |
| `contextMenus` | Add the image scanning command to the context menu. |
| `scripting` | Display the selection overlay and scan results, and locate images on demand. |
| `<all_urls>` | Fetch user-selected images even when hosted on a different domain. |

## Development

Load the cloned repository directly as an unpacked extension. No build step is needed. See [background.js](background.js) for decoding and routing, [content.js](content.js) for selection and notifications, and [popup/](popup/) for the toolbar interface. Keep the [English](_locales/en/messages.json) and [Chinese](_locales/zh_CN/messages.json) message keys in sync.

Project code is MIT licensed. Bundled [jsQR 1.4.0](https://github.com/cozmo/jsQR) is distributed under [Apache-2.0](jsQR-LICENSE.txt).
