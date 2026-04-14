# NeoCloud 個股戰情儀表板

追蹤 AI 基礎設施（NeoCloud）四大個股的合約訂單、資料中心執行進度、財務健康與信用風險。

**追蹤標的：** NBIS・CRWV・IREN・CIFR

## 線上查看

🔗 **互動版：** `https://{你的帳號}.github.io/{repo名稱}/`

🔗 **靜態版：** `https://{你的帳號}.github.io/{repo名稱}/static.html`

## 儀表板涵蓋六大面向

| 面向 | 說明 |
|------|------|
| 個股總覽 | 股價、市值、日漲跌 |
| 合約訂單簿 | 已簽訂合約金額、客戶、期限 |
| 資料中心容量 | MW 建設進度、GPU 部署規模 |
| 財務健康 | 營收、成長率、EBITDA、FCF |
| 信用風險 | 債務槓桿、債券殖利率、再融資風險 |
| 2026 展望 | 營收指引、關鍵催化劑 |

## 檔案結構

```
neocloud/
├── index.html          # 互動式 React 儀表板（主頁）
├── static.html         # 靜態一頁式版本（適合列印／截圖）
├── data/
│   └── latest.json     # 最新數據（每次更新只需改這裡）
├── SKILL.md            # Cowork 自動更新指引
└── README.md
```

## 數據更新方式

詳見 [SKILL.md](SKILL.md)。

---

> ⚠️ 本儀表板為研究用途，**非投資建議**。
