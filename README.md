# 綠果工具 Green Fruit Tools

專門放資料的網站，窄框架、單色圖標、高級感介面。
網站：https://app.sowking.top/

## 檔案結構

```
/
├── index.html                     綠果工具主網站
├── green-fruit-tools-icon.png     App 圖示（180×180 PNG）
├── install/
│   ├── index.html                 iOS 安裝中心頁面
│   └── 綠果工具.mobileconfig      Web Clip 描述檔
└── README.md
```

## Web Clip 原理

iOS Web Clip 是 Apple 官方的描述檔機制（`com.apple.webClip.managed`）：
描述檔裡寫好名稱、網址與圖示，iPhone 安裝後在主畫面建立圖示，
點開以獨立視窗（FullScreen）開啟網站。不需要 IPA、企業憑證或
Apple Developer 帳號。描述檔未簽署，安裝時 iOS 會顯示未簽署提示。
本描述檔只含 Web Clip 一個 Payload，不含 MDM、VPN 或憑證，可隨時移除。

安裝頁面：https://app.sowking.top/install/

## 如何更換 Icon

1. 準備 180×180 PNG，覆蓋 `green-fruit-tools-icon.png`。
2. 重新產生 mobileconfig（見下方），圖示是 Base64 嵌入描述檔，
   只換 PNG 檔案不會更新已安裝的圖示，使用者需重新安裝描述檔。

## 如何修改網站網址

編輯 `install/綠果工具.mobileconfig` 裡 Web Clip Payload 的 `URL` 值，
同時更新安裝頁面的返回連結。

## 如何重新產生 mobileconfig

描述檔是標準 plist XML。圖示以 Base64 寫入 `Icon` 的 `<data>` 欄位。
用 Python `plistlib` 產生最可靠：

```python
import plistlib, uuid, pathlib
icon = pathlib.Path("green-fruit-tools-icon.png").read_bytes()
profile = {
    "PayloadType": "Configuration",
    "PayloadVersion": 1,
    "PayloadIdentifier": "top.sowking.greenfruit.profile",
    "PayloadUUID": str(uuid.uuid4()).upper(),
    "PayloadDisplayName": "綠果工具",
    "PayloadContent": [{
        "PayloadType": "com.apple.webClip.managed",
        "PayloadVersion": 1,
        "PayloadIdentifier": "top.sowking.greenfruit.webclip",
        "PayloadUUID": str(uuid.uuid4()).upper(),
        "PayloadDisplayName": "綠果工具",
        "Label": "綠果工具",
        "URL": "https://app.sowking.top/",
        "IsRemovable": True,
        "FullScreen": True,
        "Icon": icon,
    }],
}
pathlib.Path("install/綠果工具.mobileconfig").write_bytes(plistlib.dumps(profile))
```

每次重新產生請換新的 PayloadUUID。

## 如何部署 GitHub Pages

倉庫 `sowking66/app`，Pages 設定：Deploy from a branch、main、/(root)，
自訂域名 `app.sowking.top`（Cloudflare DNS CNAME 指向 sowking66.github.io）。
推送 main 分支後約 1–10 分鐘生效。

注意：GitHub Pages 無法自訂 MIME Type 與 Content-Disposition。
`.mobileconfig` 在 Pages 上實際回傳的 Content-Type 以實測為準；
iOS Safari 對描述檔下載的辨識主要看副檔名與內容，實務上可正常安裝。
若某天 iOS 變嚴格，替代方案是把描述檔改由 Cloudflare Worker 提供，
在 Worker 回應中設定 `Content-Type: application/x-apple-aspen-config`
與 `Content-Disposition: attachment`。

## 如何測試 iPhone 安裝

1. iPhone Safari 開 https://app.sowking.top/install/
2. 點「立即安裝」，允許下載描述檔
3. 設定 → 已下載描述檔 → 安裝，輸入手機密碼
4. 主畫面出現綠果工具圖示，點開為獨立視窗
5. 移除測試：設定 → 一般 → VPN 與裝置管理 → 綠果工具 → 移除描述檔
