# `get_classified_videos()` 回傳格式（v2 修正版）

該函式會回傳一個 `List[Dict]`，每個元素代表一部影片的分類結果，包含主分類、遊戲名稱、命中關鍵字等資訊。

---

## ✅ 結構說明

```ts
{
  videoId: string;                // YouTube 影片 ID
  title: string;                  // 影片標題
  publishDate: string;           // 發佈時間（ISO 格式）
  duration: number;              // 影片長度（秒）
  type: "live" | "videos" | "shorts"; // 正規化後的影片類型
  matchedCategories: string[];   // 命中的主分類（可能多個）
  game: string | null;           // 若命中「遊戲」分類，為標準化遊戲名稱；否則為 null
  matchedKeywords: string[];     // 命中的關鍵字
  matchedPairs: Array<{
    main: string;                // 主分類名稱（如：遊戲、雜談）
    keyword: string;             // 命中的分類關鍵字（或遊戲名稱）
    hitKeywords?: string[];      // 僅當主分類為「遊戲」時存在：實際命中的所有 keyword
  }>;
}
```

---

## 🧩 欄位用途說明

| 欄位名稱         | 說明 |
|------------------|------|
| `videoId`        | YouTube 的唯一 ID |
| `title`          | 原始影片標題，用於分類關鍵字比對 |
| `publishDate`    | ISO 8601 格式的影片發佈時間 |
| `duration`       | 單位為秒的影片長度 |
| `type`           | 正規化類型，值為 `"live"`、`"videos"` 或 `"shorts"` |
| `matchedCategories` | 命中的主分類，如：遊戲、雜談、節目、音樂，若完全未命中則為 `["未分類"]` ("未分類"類別實際不會填入，前端會以空陣列為基準判斷)|
| `game`           | 若命中主分類「遊戲」，此欄為命中的遊戲標準名稱；否則為 `null` |
| `matchedKeywords`| 所有命中的關鍵字（不重複），包含主分類與遊戲類別用 |
| `matchedPairs`   | 主分類與命中關鍵字的對應列表。若為遊戲類別，會額外加上 `hitKeywords` |

---

## 🛠️ 補充說明與例外處理

- 若 `normalize_video_item()` 失敗，該影片會被跳過，不出現在回傳結果中。
- 若分類設定為空（`settings/config` 不存在），會回傳空陣列。
- 若影片標題未命中任何關鍵字，且設定中有 `其他` 類別，會強制分類為 `["未分類"]`。
- `matchedKeywords` 與 `matchedCategories` 皆會去除重複項目。
- `matchedPairs` 中 `"main"` 表示主分類，非 `"category"`（原文件描述錯誤）。
- 遊戲類別命中時只會保留第一筆命中的遊戲名稱。

---

## 📋 範例資料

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
    {
      "main": "遊戲",
      "keyword": "健身環大冒險",
      "hitKeywords": ["健身環", "冒險"]
    }
  ]
}
```