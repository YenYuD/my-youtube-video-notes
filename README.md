# my-youtube-video-notes

YouTube 影片逐字稿（繁體中文校正版），用來以閱讀取代觀看。

## 結構

- `transcripts/`：校正後的逐字稿，檔名為影片原始標題
- `articles/`：非 YouTube 的文章筆記，保留原檔內容
- `raw/`：轉錄工具的原始輸出，檔名為 `影片ID.json`（含時間軸）或 `影片ID.txt`（純文字）

## 流程

```mermaid
flowchart TD
    A["貼 YouTube 連結給 Claude<br/>（/youtube-transcript-to-repo）"] --> B["TubeTranscript 取得逐字稿"]
    B --> C{"影片有字幕？"}
    C -- 有 --> E["拿到原始逐字稿"]
    C -- 沒有 --> D["由音訊轉錄<br/>約等 60 秒後再取一次"]
    D --> E
    E --> F["查影片原始標題與頻道<br/>（YouTube oEmbed）"]
    F --> G["校正成繁體中文<br/>簡轉繁、修正聽錯、補標點與分段、加小節標題"]
    G --> H{"有損壞段落？"}
    H -- 有 --> I["依殘存字句重建大意<br/>段首標 ⚠️，無法還原就寫明"]
    H -- 沒有 --> J["寫入檔案"]
    I --> J
    J --> K["transcripts/影片標題.md"]
    J --> L["raw/影片ID.json 或 .txt"]
    J --> M["README 目錄新增一列"]
    K --> N["commit 並 push 到 main"]
    L --> N
    M --> N
    N --> O["Claude 回報：檔案路徑、品質說明、重點整理"]
```

文字版：

1. 貼 YouTube 連結給 Claude，由 `youtube-transcript-to-repo` skill 接手。
2. 透過 TubeTranscript 取得逐字稿；影片沒字幕時由音訊轉錄。
3. 查影片原始標題與頻道。
4. 校正聽錯之處並轉成繁體中文，損壞段落標 ⚠️。
5. 寫入 `transcripts/`、`raw/` 並更新本頁目錄，推上 `main`。

### 已知限制

- 中英夾雜的影片，音訊轉錄可能把中文旁白誤轉成英文，這些段落只能重建大意。
- 逐字稿只有聲音，畫面上的投影片、圖表、示範不會出現在文字裡。
- 有字幕的影片可能拿不到時間軸。

## 標記

- ⚠️：該段原始轉錄損壞，內容為依殘存字句重建的大意，非逐字

## 目錄

| 日期 | 標題 | 影片 |
|---|---|---|
| 2026-12-20 | [寫程式交給 AI 之後，工程師還剩什麼？五位重量級人物的共識與分歧](<transcripts/寫程式交給 AI 之後，工程師還剩什麼？五位重量級人物的共識與分歧.md>) | https://youtu.be/soLgqhirjt4 |
| 2026-12-20 | [一行程式碼都沒看，她怎麼發現 AI 的設計有問題？｜專訪前 Meta Tech Lead Jocelin Ho](<transcripts/一行程式碼都沒看，她怎麼發現 AI 的設計有問題？｜專訪前 Meta Tech Lead Jocelin Ho.md>) | https://youtu.be/r9htUo8z0-Y |
| 2026-12-20 | [Migrating the Messages API from Python to Rust](<transcripts/Migrating the Messages API from Python to Rust.md>) | https://youtu.be/fTWF6Z_CdyA |
| 2026-12-24 | [I Lead Claude Duet. Here Are My 10 Favorite Use Cases \| Karan Ahuja](<transcripts/I Lead Claude Duet. Here Are My 10 Favorite Use Cases \| Karan Ahuja.md>) | https://youtu.be/0mBU9pch-SI |
| 2026-12-25 | [Rethinking Claude Code Best Practices — Lydia Hallie, Anthropic](<transcripts/Rethinking Claude Code Best Practices — Lydia Hallie, Anthropic.md>) | https://youtu.be/vlfCjWuv4es |
| 2026-12-25 | [From Assistant to Software Factory - 3 levels](<transcripts/From Assistant to Software Factory - 3 levels.md>) | https://youtu.be/nxi9M5jVTs0 |
| 2026-12-27 | [What Should You Study as AI Moves Fast? Advice from Afshine & Shervine Amidi at Stanford](<transcripts/What Should You Study as AI Moves Fast? Advice from Afshine & Shervine Amidi at Stanford.md>) | https://youtu.be/2h8Fy23XQv0 |
| 2026-12-28 | [什麼是 Harness Engineering？AI 程式代理的六個組成（標題依內容所下）](<transcripts/2026-12-28-what-is-harness-engineering-v5Uqw_HnVL4.md>) | https://youtu.be/v5Uqw_HnVL4 |
| 2026-12-28 | [Stanford CS329Z Introduction — What Are Agentic Systems?（標題取自第三方摘要站）](<transcripts/2026-12-28-stanford-cs329z-intro-agentic-systems-DGI4vucR71w.md>) | https://youtu.be/DGI4vucR71w |
| 2026-12-28 | [Anthropic, Claude, Claude Code, AI Agents & the Future of Programming \| Lex Fridman Podcast #507](<transcripts/Anthropic, Claude, Claude Code, AI Agents & the Future of Programming | Lex Fridman Podcast #507.md>) | https://youtu.be/Ghu6Od2nCuA |

## 文章筆記

| 日期 | 標題 | 來源 |
|---|---|---|
| 2026-12-24 | [Claude Code 中文教學](<articles/Claude Code 中文教學.md>) | https://www.threads.com/@boris_cherny/post/DhTZKwek_om |
