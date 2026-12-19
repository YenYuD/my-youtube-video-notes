# my-youtube-video-notes

YouTube 影片逐字稿（繁體中文校正版），用來以閱讀取代觀看。

## 結構

- `transcripts/`：校正後的逐字稿，檔名為 `日期-主題-影片ID.md`
- `raw/`：轉錄工具的原始輸出（JSON，含時間軸），檔名為 `影片ID.json`

## 流程

1. 取得逐字稿（影片無字幕時由音訊轉錄）
2. 校正聽錯之處並轉成繁體中文
3. 存進這個 repo

## 標記

- ⚠️：該段原始轉錄損壞，內容為依殘存字句重建的大意，非逐字

## 目錄

| 日期 | 主題 | 影片 |
|---|---|---|
| 2026-12-20 | [寫程式交給 AI 之後，工程師的價值還剩什麼？](transcripts/2026-12-20-ai-coding-engineer-value-soLgqhirjt4.md) | https://youtu.be/soLgqhirjt4 |
