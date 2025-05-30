```
{
  "videoId": str,               # YouTube 影片 ID
  "title": str,                 # 影片標題
  "publishDate": str,          # 發佈時間（ISO 格式字串）
  "duration": int,             # 影片長度（秒數）
  "type": str,                 # 影片類型（已正規化，如 "live" / "videos" / "shorts"）
  "matchedCategories": List[str],     # 主分類命中結果（可能為空或多個）
  "game": Optional[str],              # 若命中遊戲分類，此為主遊戲名稱
  "matchedKeywords": List[str],       # 被命中的關鍵字
  "matchedPairs": List[Dict]          # 被命中的分類關鍵字組（含關聯資訊）
}
```
```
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