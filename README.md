# Personal Design Skill · v0.5.3

製作可編輯 PowerPoint 簡報、改版既有簡報、檢查內容與版面品質的 Skill。
A presentation design skill for editable PowerPoint decks, revisions of existing decks, and content/layout quality review.

Copyright (c) 2026 Anna. Licensed under the [MIT License](LICENSE)。依賴、選用字型與內附插畫素材另有授權，見 [Third party notices](THIRD_PARTY_NOTICES.md)。

![從來源資料到 6 頁可編輯簡報的範例](examples/01-new-deck-6-pages.png)

*範例使用合成示範資料，非實際統計。*

## Features

- **新建簡報：** 從來源資料與規格建立原生 PPTX。圖表、表格、流程圖是 PowerPoint 的原生物件，可直接點選編輯，不是貼圖。
- **改版既有簡報：** 在副本上做保存式編修。只改動你授權的文字或物件，並比對其餘部分有沒有被動到。
- **品質檢查（QA）：** 檢查字級、字型替換、物件重疊、版面平衡、語言標記、文字與背景的對比，並產出 JSON 報告與逐頁渲染圖。
- **資訊設計規則：** 依資料關係選圖：精確查值用表格，同單位比較用長條，時間變化用折線，假設關係用有標籤的連線。並要求記錄來源、單位與分母。
- **文案規則：** 頁面標題只命名主題，不把發現或數字寫進標題；有依據的主張放在內文下方一行。
- **六套預設色票：** 預設「黑藍紅」；想換色時可列出全部色票並產生預覽圖，由使用者選擇。
- **插畫素材：** 內附 Open Doodles、Humaaans、Open Peeps、IRA Design 四套 SVG 素材（背景透明，PowerPoint 內可單獨移動），授權見 Third party notices。
- **風格選擇：** 簡潔正式，或溫暖手繪插畫（暖紙白色票）。沒指定時詢問一次。
- **手繪向量插畫：** 以程式繪製，一個物件一張圖，可分開移動；用於封面、章節頁、結尾頁，並可與內容頁合併成一份簡報。
- **需求檢查：** 定好風格後列出需要的字型與套件，徵得同意才安裝。
- **內容保護：** 區分「忠實呈現／主動轉譯／深度編輯」，不得捏造數字、引文或因果。
- **字型與素材：** 製作前預檢字型，記錄素材來源與授權。

## Quick Start

需求：Python 3。已測試 3.12 與 3.15。完整渲染另需 LibreOffice 與 Poppler。

**macOS（Homebrew）**

```bash
brew install cairo poppler
brew install --cask libreoffice
brew install --cask font-noto-sans-cjk-tc
```

```bash
curl -L -o Personal_Design_Skill_v0.5.3.zip \
  https://github.com/o3oan/personal-design-skill/releases/download/v0.5.3/Personal_Design_Skill_v0.5.3.zip
unzip Personal_Design_Skill_v0.5.3.zip
cd personal-design
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

**macOS 必設：** CairoSVG 需要讓 Python 找得到 Homebrew 的 cairo，否則含 SVG 的功能會報 `no library called "cairo-2" was found`。

```bash
export DYLD_FALLBACK_LIBRARY_PATH=/opt/homebrew/lib
```

（Intel Mac 改用 `/usr/local/lib`。）範例簡報使用 `Noto Sans CJK TC`（上面最後一行安裝）；要用其他已安裝字型，在範例指令的專案路徑後面加上字型名稱。缺字型時建置會停在 `FONT_DECISION_REQUIRED`。自己寫規格時，繁中簡報請加 `Deck(..., locale='zh-TW')`，中文才有語言標記。

**驗證安裝**

```bash
python -B scripts/workflow.py verify-package
python -B scripts/workflow.py doctor
python -B -m unittest discover -s tests
```

`doctor` 會列出缺少的工具與字型。全部測試通過約需 30 秒。

**產生範例簡報（6 頁）**

```bash
python -B examples/quickstart_deck.py ../demo-project
python -B scripts/workflow.py build ../demo-project/deck-spec.json --root ../demo-project --outdir ../demo-out
```

輸出資料夾必須是尚未存在的新資料夾。成品是 `demo-out/deck.pptx`，另有 `qa.json` 與 `renders/` 逐頁圖。規格怎麼寫見 ZIP 內的 `references/spec-quickstart.md`。

**更換色票**

```bash
python -B scripts/workflow.py palettes --preview palettes.png
```

列出全部色票的色碼與適用情境，並產生預覽圖。選定後，在規格程式裡建立 `Deck(project, font, palette='色票 id')`。

**手繪插畫頁（v0.5.3）**

需要源泉圓體 TW（或改用思源黑體 TC、思源宋體 TC）。先檢查缺什麼，再產生三頁範例並併入內容簡報：

```bash
python -B scripts/style_preflight.py --style illustrated
python -B examples/warm_vector_deck.py ../art.pptx
python -B scripts/merge_decks.py ../demo-out/deck.pptx ../art.pptx ../merged.pptx --order A1,C1,C2,C3,A2,C4,C5,C6,A3
```

`A` 是插畫頁、`C` 是內容頁，數字是原檔頁次；每一頁都要列一次。畫法與限制見 ZIP 內的 `references/illustration-warm-vector.md`。

**在 Codex 或 Claude Code 使用：** 把解壓後的 `personal-design/` 放進該環境的 skills 資料夾，保持資料夾完整，入口是 `SKILL.md`。然後直接下指令，例如「將附件中的定稿改成 16:9 現場簡報，保留原文與所有引文」。

## Examples

以下案例都是用本版套件實際產生的結果，資料為合成示範資料。

### 1. 從零製作 6 頁簡報

由一份 Python 規格建出：帶插畫的封面、關鍵數字、重點月份以強調色標示的長條圖、對照表、流程圖與結尾頁。圖表、表格與流程圖都是原生物件，可在 PowerPoint 裡直接編輯；插畫是背景透明的 SVG，可單獨移動。頁面標題只命名主題，有依據的主張放在內文下方一行，字級用 40／28／20，只有一個強調色。QA 沒有失敗項，只有需人工看圖的版面提醒（結尾頁與封面本來就稀疏）。

![6 頁簡報](examples/01-new-deck-6-pages.png)

### 2. 換色票

預設是「黑藍紅」。要換色時，Skill 會列出全部色票和預覽圖，由你選擇，不會替你決定。

![色票預覽](examples/04-palettes.png)

### 3. 修改既有簡報的單一標題

只改第 3 頁標題的一個文字節點，其餘部分不動，保存檢查回報只有 `slide3.xml` 有變更。

| 修改前 | 修改後 |
|---|---|
| ![before](examples/02-edit-before.png) | ![after](examples/02-edit-after.png) |

### 4. 檢查品質不佳的簡報

刻意做了一份有問題的簡報：標題太大而換行、內文只有 9–10 pt、淺灰字、文字重疊、使用五種字型。

![有問題的簡報](examples/03-qa-input-bad-deck.png)

QA 找到：小字、字型被替換（Critical）、物件重疊、字級下限失敗、五種字型，以及淺灰字與背景的低對比（約 1.9:1，歸為 Major）。

## Design Philosophy

這不是套版型的簡報模板。構圖由內容關係決定：比較需要共同基準，查值需要清楚的欄列，假設關係需要可辨認的連線。

- 以留白、精確對齊與字體層級建立節奏，避免機械置中與平均分布。
- 避免無資訊功能的漸層、發光、玻璃擬態、裝飾性幾何與泛濫圖示。插畫只在內容適合時使用，不用來代替資料。
- 一般內容頁用淺色背景；深色背景留給封面、章節頁與 Q&A、致謝頁。淺色背景不用淺色文字。
- 內容與視覺權限分開選擇：先決定能不能改文字，再決定能改多少視覺。
- 機器檢查不能代替人工複核。工具輸出永遠標示 G1–G4 需獨立審查，沒有「自動通過設計」。作者本人不能替自己簽 PASS。

細則見 ZIP 內的 `SKILL.md`、`profiles/editorial-visual.md` 與 `PUBLIC_RULES_OVERVIEW.md`。

## Compatibility

| 環境 | 狀態 |
|---|---|
| macOS（Apple Silicon）、Python 3.12 與 3.15、LibreOffice 渲染 | 已測試：安裝、v0.5.2：257 項測試、範例建置與渲染皆通過；v0.5.3 在 Python 3.12 通過 260 項測試，3.15 未重測 |
| Microsoft PowerPoint for Mac（繁體中文介面） | 已測試：範例簡報可開啟；圖表、表格、流程圖顯示正常；SVG 插畫可「轉換成圖形」並取消群組後單獨選取 |
| 用 python-pptx 讀取、修改、存檔 | 已測試 |
| PowerPoint for Mac：v0.5.3 插畫頁與合併後的簡報 | 可開啟；插畫物件可分開移動 |
| 在 Claude 的代理人環境由代理人自行載入 Skill 並完成整個流程 | 已測試兩次（全新代理人、只讀 Skill 文件）：第二次一次建置成功、沒有錯誤；樣本很小，不代表所有情況 |
| Windows、Linux | 未驗證 |
| 其他 PowerPoint 版本、Keynote、Google 簡報 | 未驗證 |
| 沒有預先安裝思源黑體、源泉圓體時的行為 | 未驗證 |

## Limitations

- 套件不附字型與 Python 依賴。字型與系統工具須另行安裝並遵守各自授權。PyMuPDF 為 AGPLv3 或商業授權，CairoSVG 為 LGPLv3。
- 主要為繁體中文工作流程設計，其他語言需自行設定語言標籤並檢查字型涵蓋。
- 目前不是「貼上文字就產生簡報」的一鍵工具：代理人需要依資料寫一份 Python 規格。模板提供乾淨的骨架，簡報有沒有節奏與設計感，仍取決於內容安排、圖表選擇與是否適合放插畫。
- 檢查是本地機器檢查，不能判斷「設計得好不好」。PowerPoint 動畫、播放效果仍須在目標程式確認。文字對比檢查只涵蓋明確指定的文字顏色。
- 內附插畫為手繪或扁平風格，不適合所有正式場合。IRA Design 素材使用 CSS 樣式，Compiler 路徑不支援，需走直接製作路徑；少數其他檔案含 Compiler 不支援的結構，會報明確錯誤。
- 內建預設為 16:9 現場投影（正文最小 20 pt），其他情境請自訂 preset。

## Troubleshooting

| 訊息 | 原因與處理 |
|---|---|
| `no library called "cairo-2" was found` | 未安裝或找不到 cairo。`brew install cairo`，並設定 `export DYLD_FALLBACK_LIBRARY_PATH=/opt/homebrew/lib`。 |
| 測試出現 `Start directory is not importable` | 不要加 `-t`。請在 `personal-design/` 目錄執行 `python -B -m unittest discover -s tests`。 |
| `FileExistsError` 或 `Output directory must not exist` | 輸出資料夾必須是新的。換一個名稱，或先刪除舊資料夾。 |
| `layout problems before build: page p1: outside_safe_area [note]` | 物件超出安全區（畫布減去邊界，13.333×7.5 時為 12.333×6.5 吋）。訊息會列出頁面、規則與物件，調整座標即可。 |
| `chart relationship mismatch: a bar chart uses relationship 'comparison'` | 圖表類型與關係要配對：bar→comparison、line→trend、stacked→part-to-whole、scatter→association。 |
| `explicit time positions required` | 折線圖需在資料中加入 `time_positions`，例如 `[1,2,3,4,5,6]`，且間距必須相等。 |
| `unsupported edge relation 'xxx'` | 圖解連線的 `relation` 只能是 flow、optional、association、hypothesis、hierarchy、dependency。 |
| `text ... has contrast ... (< 7:1)` | 文字與背景對比不足。淺色背景用深色字，深色背景用淺色字。 |
| `unknown palette 'xxx'` | 色票 id 錯誤。執行 `python -B scripts/workflow.py palettes` 查看可用色票。 |
| 文字編修工具回報 `valid slide part, shape ID and changed non-empty text required` | `--slide-part` 要寫成 `ppt/slides/slide2.xml`（開頭不加 `/`）；`--shape-id` 要是數字；`--old` 與 `--new` 不可相同。 |
| `authorized text missing or ambiguous` | `--old` 必須與該文字節點的**完整文字**一致，不能只寫一部分。錯誤訊息會列出該形狀裡的文字節點。 |

需要完整錯誤追蹤時，設定 `PERSONAL_DESIGN_DEBUG=1`。

## Download

[Personal_Design_Skill_v0.5.3.zip](https://github.com/o3oan/personal-design-skill/releases/download/v0.5.3/Personal_Design_Skill_v0.5.3.zip)（約 7 MB，674 個檔案）。解壓後保留完整的 `personal-design/` 資料夾，`SKILL.md` 是入口，內附 README 說明設定、依賴與本機檢查。

SHA-256：`324a81ab0bab0d7439916c1ed7cdd6ab40072f0b2c7685d1f7d3d143d331a9a2`

ZIP 內含四套第三方 SVG 插畫素材，授權見 [Third party notices](THIRD_PARTY_NOTICES.md)；不含字型、Python 依賴與本地驗收用的 PPTX/PDF。此版的 ZIP 已核對逐檔 SHA-256，並在 macOS 上通過完整測試（見 Compatibility）。舊版 [v0.5.2](https://github.com/o3oan/personal-design-skill/releases/tag/v0.5.2)、[v0.5.1](https://github.com/o3oan/personal-design-skill/releases/tag/v0.5.1) 與 [v0.5.0](https://github.com/o3oan/personal-design-skill/releases/tag/v0.5.0) 仍可下載。
