# stock-watchlist-data

自選股清單的資料快照，由本機 `python -m backend.app.cloud_sync` 自動產生並推送。
請勿手動修改，下次同步會被覆蓋。

- `data/meta.json`：匯出時間與最新交易日
- `data/watchlist.json`：自選股清單（含關注標記與排序）
- `data/daily/<代號>.json`：每日股價與法人買賣資料
