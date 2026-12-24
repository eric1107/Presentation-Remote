# SlideCue 簡報講稿遙控 Presentation Remote with Notes

用 Android 手機當簡報遙控器：手機透過藍芽模擬成鍵盤（Bluetooth HID），控制筆電上的 PowerPoint 上一頁／下一頁／開始／結束，同時在手機中間大字顯示每一頁的講稿。

**筆電不用安裝任何程式、不開網路 port、不需要 WiFi。** 因為手機是以藍芽鍵盤身分連線，公司防火牆擋入站連線、筆電不能裝桌面 companion 程式時，一樣能用。

## 功能

- 上一頁／下一頁大按鈕（也可左右滑動）、開始簡報（F5）、從目前頁開始（Shift+F5）、結束（Esc）、跳頁
- 中間大字講稿，字體大小可調，螢幕常亮，按鍵震動回饋
- 講稿可更換：匯入 Markdown / txt / json 講稿檔（主推，輕量）；也支援匯入.pptx 自動抽標題與備註（上限 30 MB，太大的檔案建議改匯出講稿檔）
- 講稿可切換中文／全文／英文顯示（依講稿檔內的區段標記）
- 不收集任何資料、沒有網路權限、無廣告無追蹤。詳見[隱私政策](docs/privacy-policy.html)

## 配對方式（順序重要）

1. 先在手機開啟 app，保持在前景。
2. 再從筆電的藍芽設定新增裝置，配對你的手機。配對當下 app 要開著，手機才會宣告自己是鍵盤。
3. 如果之前配對過但沒以鍵盤身分連上，先在筆電移除舊配對，再照上面順序重配。
4. app 狀態顯示已連線加筆電名稱後，先點一下 PowerPoint 成為前景視窗，即可翻頁。

同一時間只能一個藍芽鍵盤 app 連筆電，使用前請關閉其他同類 app。

## 講稿檔格式

Markdown 或純文字即可，每頁用 `---` 分隔，第一行是標題：

```markdown
# 開場

各位好，今天報告的主題是……

接下來先看背景。
[English]
Good morning, today's topic is…
---
# 背景

這一頁說明……
```

區段標記（[English]）都是選填，純文字講稿也可以直接匯入。

## 目前狀態

Google Play 內部測試準備中。

---

## English summary

**Presentation Remote with Notes** turns an Android phone into a presentation clicker. The phone acts as a Bluetooth keyboard (HID), sending PageUp / PageDown / F5 / Esc to PowerPoint on your laptop, while showing large speaker notes for each slide on the phone screen.

- **No laptop software to install, no network ports, no WiFi needed** — the phone connects as a Bluetooth keyboard, so it works even when the laptop firewall blocks inbound connections or company policy forbids installing companion apps.
- Big prev/next buttons (plus swipe), start (F5), start from current slide (Shift+F5), end (Esc), jump to slide, adjustable notes font size, keep-screen-on, haptic feedback.
- Speaker notes are replaceable: import lightweight Markdown / txt / json notes files (recommended), or a.pptx (up to 30 MB) to extract titles and notes automatically.
- No data collection, no Internet permission, no ads or tracking. See the [privacy policy](docs/privacy-policy.html).

**Pairing order matters:** open the app first and keep it in the foreground, then pair the phone from the laptop's Bluetooth settings, so the phone announces itself as a keyboard. If a previous pairing did not connect as a keyboard, remove it on the laptop and pair again in this order.

**Status:** Google Play internal testing in preparation.
