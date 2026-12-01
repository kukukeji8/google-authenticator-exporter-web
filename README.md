# google-authenticator-exporter-web

在浏览器中解析 Google Authenticator 导出二维码和标准 TOTP 二维码，提取账户密钥，支持复制密钥、重新生成二维码及导出 JSON。所有解析均在本地完成，不会上传二维码或密钥。

## 使用

在线打开：<https://kukukeji8.github.io/google-authenticator-exporter-web>

也可以下载 `index.html`，直接在浏览器中打开。

### 输入方式

- **粘贴链接**：支持 `otpauth-migration://offline?data=...` 和 `otpauth://totp/...`，可每行输入一条。
- **上传图片**：支持一次上传多张二维码图片。
- **摄像头扫码**：支持 GA 多批次导出二维码和标准 TOTP 二维码。

图片识别和摄像头扫码首次使用需要联网加载识别引擎。摄像头功能需要通过 HTTPS 或 localhost 访问；高密度二维码应居中、保持清晰并占画面一半以上。

### 解析结果

- 密钥默认模糊隐藏，可悬停查看或全部展开。
- 支持复制单个账户密钥。
- 支持重新生成标准 `otpauth://totp/...` 二维码，方便导入其他验证器。
- 支持预览和下载完整 JSON。

感谢 [krissrex/google-authenticator-exporter](https://github.com/krissrex/google-authenticator-exporter) 提供的 Google Authenticator 导出数据解析思路。

---

## English

Decode Google Authenticator export QR codes and standard TOTP QR codes in your browser, extract account secrets, copy them, regenerate QR codes, and export JSON. All parsing happens locally; QR codes and secrets are never uploaded.

### Usage

Open online at <https://kukukeji8.github.io/google-authenticator-exporter-web>

You can also download `index.html` and open it directly in a browser.

### Input methods

- **Paste links**: supports `otpauth-migration://offline?data=...` and `otpauth://totp/...`, one per line.
- **Upload images**: upload multiple QR code images at once.
- **Camera scan**: supports GA multi-batch export codes and standard TOTP QR codes.

Image recognition and camera scanning download the recognition engines on first use. Camera access requires HTTPS or localhost. For high-density QR codes, keep the code centered, sharp, and filling at least half the view.

### Decoded results

- Secrets are blurred by default; hover to reveal or expand them all.
- Copy a single account secret.
- Regenerate a standard `otpauth://totp/...` QR code to import into another authenticator app.
- Preview and download the full JSON.

Thanks to [krissrex/google-authenticator-exporter](https://github.com/krissrex/google-authenticator-exporter) for the Google Authenticator export parsing approach.