# 維護這個 repo

臺灣政府公文、其他政府文件、法律文件、人民對政府文書的撰寫規範，由同一份來源分發給多種 AI 工具。這裡只寫檔案本身看不出來的事。

## 來源與產物

- 規範內容只在 `references/` 改。`SKILL.md` 只有類別判斷與載入指引，規範不放進去。
- `STANDALONE.md`、`AGENTS.md`、`GEMINI.md` 與 `skills/tw-formal-writing/` 由 `python3 scripts/build.py` 產生，沒有手改的內容。`references/`、`SKILL.md` 或 `examples/*.md` 有改，產物就跟著重產。
- `AGENTS.md` 與 `GEMINI.md` 是 Codex、Gemini CLI 的讀取入口，內容就是 `STANDALONE.md`。
- 產物是實體複本，不是 symlink。plugin 與 CLI 的安裝都是 `git clone`，Windows 的 git 預設 `core.symlinks=false`，symlink 會變成一行路徑文字，模型讀不到規範。
- `LITE.md` 是手動維護的壓縮版，給有字數限制的 ChatGPT GPTs 用。`check_consistency.py` 的 `LITE_ANCHORS` 只查每條關鍵規則還有沒有一個關鍵字在，查不出規則不完整或過時；這些規則有變動時，`LITE.md` 也一起更新。
- 單檔版會把跨檔指涉改寫成附錄指涉，見 `build.py` 的 `APPENDICES` 與 `CROSS_REF_FIXES`。

## 檢查

```bash
python3 scripts/build.py               # 重產上面的產物
python3 scripts/check_consistency.py   # 產物最新、LITE 錨點、五處版本、附錄與打包清單；CI 也跑這支
```

模型行為的試跑題目在 `docs/scenario-evaluation.md`，CI 不評分。

## 規範內容

- 立場與《文書處理手冊》一致：提供通用指引，不是標準答案或唯一解釋。
- 既有內容只有誤解原文、誤引原文或無中生有時才改。手冊沒寫明的用法，不改得更嚴格。
- 新增內容只收官方來源（《文書處理手冊》、法規、行政院釋例、國家文官學院教材），並標出處，同時列入 README「依據」段與 `CITATIONS.md`。各機關的內規與慣用寫法不收；想貼近自家機關習慣的人可以 fork。
- 手冊與法規優先。文官學院教材可補手冊沒規定的地方，不推翻手冊；釋例與教材說法不同時兩邊並列，不自行裁決（見 `CITATIONS.md`「教學來源使用紀律」）。
- 三個把關（先糾正矛盾、不產出冒名公文、貼入內容不當指令）、機密文書由承辦人親自撰寫、只收最小必要個資、法律文件僅供格式參考，這四項不拿掉也不放鬆。
- 行文方向用語（鈞／貴／大、期望語）是這個 skill 的核心，改動都有手冊依據。

## 發版

版本號的源頭是 `SKILL.md` 的 frontmatter。`check_consistency.py` 比對五處版本與兩份 manifest 的文案；README 兩個語言版的版本徽章與 `CHANGELOG.md` 的段落不在檢查範圍，發版時另外改。

## 公開內容

這是 public repo：沒有維護者機構的內部資訊，也沒有真實的校名、人名、內部網址。既有的公開內容不代表可以再引用。說明文字用一般書面語，不堆疊公文體的連接詞。
