
# `get_classified_videos()` 回傳格式說明

該函式回傳一個 `List[Dict]`，每個元素代表一部影片的分類結果。

---

## ✅ 結構說明

```python
{
  "videoId": str,                   # YouTube 影片 ID
  "title": str,                     # 影片標題
  "publishDate": str,              # 發佈時間（ISO 格式字串）
  "duration": int,                 # 影片長度（秒）
  "type": str,                     # 類型："live" / "videos" / "shorts"
  "matchedCategories": List[str], # 命中的主分類（可能為多個）
  "game": Optional[str],           # 若命中遊戲類別，此為標準化遊戲名稱
  "matchedKeywords": List[str],   # 被命中的關鍵字
  "matchedPairs": List[Dict]      # 命中組合對（主分類 + 關鍵字），常用於 UI 標示
}
```

---

## 🧩 欄位用途說明

| 欄位名稱 | 說明 |
|----------|------|
| `videoId` | YouTube 的唯一 ID |
| `title` | 原始影片標題，作為分類依據 |
| `publishDate` | 影片發佈時間，ISO 8601 格式字串 |
| `duration` | 單位為秒的影片長度 |
| `type` | 已正規化的影片類型，`"live"`, `"videos"`, `"shorts"` |
| `matchedCategories` | 命中的主分類（如：遊戲、雜談、節目、音樂），可能有多個 |
| `game` | 命中的遊戲名稱（若有） |
| `matchedKeywords` | 所有比對成功的關鍵字，用於說明或偵錯 |
| `matchedPairs` | 結構為 `[{"category": "雜談", "keyword": "繪圖"}]`，供 UI 顯示之用 |

---

## 📋 範例

```json
{
  "videoId": "abc123",
  "title": "來玩健身環大冒險！💪",
  "publishDate": "2024-11-03T20:00:00Z",
  "duration": 7200,
  "type": "live",
  "matchedCategories": ["遊戲"],
  "game": "健身環大冒險",
  "matchedKeywords": ["健身環", "冒險"],
  "matchedPairs": [
    { "category": "遊戲", "keyword": "健身環" },
    { "category": "遊戲", "keyword": "冒險" }
  ]
}
```

---

## 🔧 適用場景舉例

| 應用情境 | 相關欄位 |
|----------|-----------|
| 熱力圖 Treemap | `duration` + `matchedPairs` / `game` |
| 主題統計長條圖 | `matchedCategories` + `duration` or count |
| 顯示分類影片清單 | `title` + `matchedPairs` |
| 趨勢分析 | `publishDate` + `duration` + `matchedCategories` |
| 過濾特定主題影片 | `matchedCategories` / `game` |
