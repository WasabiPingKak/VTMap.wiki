# 📘 `get_trending_games_summary()` / `/api/trending-games` 使用文件

## ✅ 功能簡介

此函式與 API 提供 **YouTube 熱門遊戲影片趨勢分析資料**，可根據指定區間（7 / 14 / 30 天）：

- 計算熱門遊戲排行
- 回傳每日影片數供趨勢圖使用
- 整理頻道與影片列表
- 匯出頻道基本資料（名稱、大頭貼、連結）

前端可直接透過 `GET /api/trending-games?days=7` 查詢不同區間的趨勢資料。

---

## 🔧 API 與函式定義

### 後端函式

```python
def get_trending_games_summary(db: Client, days: int = 30) -> Dict[str, Any]
```

### REST API Endpoint

```http
GET /api/trending-games?days=7
```

---

## 📥 輸入參數

| 參數名稱 | 類型 | 是否必填 | 描述 |
|----------|------|----------|------|
| `days` | int | 選填 | 統計天數範圍，僅支援 `7`, `14`, `30`。預設為 `30`。 |

- 若 `days` 不合法（例如 5、0、abc），將自動 fallback 為 `30`，並記錄 log。

---

## 📤 回傳資料格式

```ts
interface TrendingGamesResponse {
  topGames: string[];
  chartData: Array<{ date: string; [game: string]: number }>;
  details: {
    [game: string]: {
      [channelId: string]: VideoItem[];
    };
  };
  summaryStats: {
    [game: string]: {
      videoCount: number;
      channelCount: number;
    };
  };
  channelInfo: {
    [channelId: string]: {
      name: string;
      thumbnail: string;
      url: string;
    };
  };
}
```

---

## 🧾 欄位說明

| 欄位 | 型別 | 說明 |
|------|------|------|
| `topGames` | `string[]` | 區間內影片數最多的前 10 款熱門遊戲 |
| `chartData` | `Array<{ date: string, [game: string]: number }>` | 各熱門遊戲每日的影片統計數（供趨勢折線圖使用） |
| `details` | `game → channelId → VideoItem[]` | 遊戲對應頻道影片清單（依上傳時間新 → 舊排序） |
| `summaryStats` | `game → { videoCount, channelCount }` | 各熱門遊戲的總影片數與活躍頻道數 |
| `channelInfo` | `channelId → { name, thumbnail, url }` | 頻道基本資料，供前端渲染卡片用 |

---

## 📦 前端 hook 用法

```ts
import { useTrendingGamesQuery } from "../hooks/useTrendingGamesQuery";

const { data, isLoading, isError } = useTrendingGamesQuery(7); // 傳入 7、14 或 30
```

你也可以搭配 `<select>` 切換天數：

```tsx
const [days, setDays] = useState(30);
const { data } = useTrendingGamesQuery(days);
```

---

## 📄 回傳資料範例（節錄）

```json
{
  "topGames": ["Minecraft", "Apex Legends", "Splatoon 3"],
  "chartData": [
    {
      "date": "2025-05-28",
      "Minecraft": 4,
      "Apex Legends": 3,
      "Splatoon 3": 2
    },
    {
      "date": "2025-05-29",
      "Minecraft": 2,
      "Apex Legends": 5,
      "Splatoon 3": 1
    }
  ],
  "details": {
    "Minecraft": {
      "UCabc001": [
        {
          "videoId": "vid001",
          "channelId": "UCabc001",
          "title": "【Minecraft】蓋一座天空之城！",
          "publishDate": "2025-05-29T14:00:00Z",
          "type": "videos"
        }
      ]
    }
  },
  "summaryStats": {
    "Minecraft": {
      "videoCount": 4,
      "channelCount": 2
    }
  },
  "channelInfo": {
    "UCabc001": {
      "name": "阿虛 V",
      "thumbnail": "https://yt3.ggpht.com/abc001/photo.jpg",
      "url": "https://www.youtube.com/channel/UCabc001"
    }
  }
}
```

---

## ✅ 備註

- 若前端切換天數（如從 30 切換到 7），React Query 會使用 `queryKey: ["trending-games", days]` 快取資料。
- 若某天沒有對應快取文件，該日將不會出現在 `chartData` 中。
- 所有影片資料來源皆來自每日的 `trending_games_daily/{YYYY-MM-DD}` 文件。
