# NeoCloud 個股戰情儀表板 - Cowork 更新指令

## 專案概要
追蹤四檔 NeoCloud / AI 基礎設施股票：NBIS、CRWV、IREN、CIFR。
發布於 GitHub Pages，定期更新數據（至少每週一次，重大事件即時更新）。

## 資料夾結構
```
neocloud/
├── index.html             ← 互動式 React 儀表板
├── static.html            ← 靜態總覽版（一頁式 A3 列印）
├── data/
│   └── latest.json        ← 最新數據（被兩個 HTML 讀取）
├── SKILL.md               ← 本檔案（Cowork 讀取用）
└── README.md
```

## 四檔標的簡介

| Ticker | 公司名稱 | 定位 | 上市 |
|--------|---------|------|------|
| NBIS | Nebius Group | AI Cloud Platform（前 Yandex） | NASDAQ |
| CRWV | CoreWeave | GPU Cloud Provider | NASDAQ |
| IREN | IREN Limited | AI Data Center（前 Iris Energy） | NASDAQ |
| CIFR | Cipher Digital | HPC Data Center（前 Cipher Mining） | NASDAQ |

## 更新內容分類

### A. 股價與市值（每個交易日）
| 指標 | 查詢關鍵字 | 來源 |
|------|-----------|------|
| NBIS 股價 | `NBIS stock price` | Yahoo Finance |
| CRWV 股價 | `CRWV stock price` | Yahoo Finance |
| IREN 股價 | `IREN stock price` | Yahoo Finance |
| CIFR 股價 | `CIFR stock price` | Yahoo Finance |

### B. 合約訂單（事件驅動，有新聞就更新）
- 新簽合約（客戶、金額、期限、容量）
- 合約修改或取消
- 新客戶贏取
- 查詢方式：搜尋 `{ticker} contract deal signed 2026`

### C. 資料中心執行進度（每月更新）
| 指標 | 查詢 | 來源 |
|------|------|------|
| MW 容量進度 | `{company} data center MW capacity update` | 公司 IR、DCD |
| GPU 部署數 | `{company} GPU deployment count` | 季報、月報 |
| 通電里程碑 | `{company} energization timeline` | 公司新聞稿 |
| CapEx 執行 | `{company} capital expenditure` | 季報 |

### D. 財務指標（季報後更新）
- 營收、營收成長率、EBITDA Margin
- FCF（自由現金流）
- 總債務、現金、淨債務
- 財報日期查詢：`{ticker} earnings date 2026`

### E. 信用風險揭露（每月或事件驅動）
| 指標 | 查詢 | 來源 |
|------|------|------|
| 債券殖利率 | `{company} bond yield` | FINRA TRACE |
| 信用評等 | `{company} credit rating Moody's S&P` | 評等機構 |
| 再融資消息 | `{company} refinancing debt` | 新聞 |
| GPU 租賃費率 | `GPU cloud rental rate trend` | 產業報告 |

## 更新步驟

### Step 1：查詢最新數據
依上述分類查詢需更新的數據。

### Step 2：更新 data/latest.json
- `stocks` 區塊：更新 price、prev_price、market_cap_B
- `contracts` 區塊：有新合約就新增條目
- `data_centers` 區塊：更新 current_MW、gpu_count
- `financials` 區塊：季報後更新
- `credit_risk` 區塊：有新的風險資訊就更新

### Step 3：同步更新 index.html 和 static.html 的硬編碼數值
- index.html 中的 `STOCKS`、`CONTRACTS`、`DATA_CENTERS`、`FINANCIALS`、`CREDIT_RISK` 常數
- static.html 中所有對應的 HTML 數值
- 更新 header 日期

### Step 4：Git 推送
```bash
cd G:\NAS資料\近期備份\美股訂閱群\工作\工具開發\Dashboard\neocloud
git add .
git commit -m "neocloud update YYYY-MM-DD: {簡述更新內容}"
git push
```

## NeoCloud 產業特殊關注點

1. **GPU 供應鏈**：Nvidia Blackwell/Rubin 供貨進度直接影響所有標的
2. **客戶集中度**：Meta、Microsoft、AWS 為主要客戶，注意合約變動
3. **電力取得**：資料中心建設瓶頸常在電力，注意各公司 MW 進度
4. **利率敏感度**：高槓桿公司（CRWV、CIFR）對利率環境非常敏感
5. **競爭態勢**：注意 APLD (Applied Digital)、WULF (TeraWulf) 等同業動態

## 注意事項
- 非投資建議，僅供研究參考
- CIFR 股票代碼為 CIFR（不是 CFIR）
- 合約金額為最大值/預估值，實際執行可能有差異
- NeoCloud 產業變化快速，重大新聞需即時更新
