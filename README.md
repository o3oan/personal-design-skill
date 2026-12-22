# Personal Design Skill · v0.5.6

製作可編輯 PowerPoint 簡報、改版既有簡報、檢查內容與版面品質的 Skill。
A presentation design skill for editable PowerPoint decks, revisions of existing decks, and content/layout quality review.

Copyright (c) 2026 Anna. Licensed under the [MIT License](LICENSE)。依賴、選用字型與內附插畫素材另有授權，見 [Third party notices](THIRD_PARTY_NOTICES.md)。

![扁平幾何插畫：分類、流程、狀態三頁](examples/05-flat-style.png)

*預設風格「扁平幾何插畫」的樣張。內容為虛構示範資料。*

## v0.5.6 更新

- **新增參考文件：** 構圖、藝術指導、字型、視覺表現、簡報媒介、文案編修與缺陷分類、交付前逐頁清單、生產路徑、PowerPoint 增益集與執行環境。`SKILL.md` 有何時讀哪一份的對照表。
- **新增視覺預設（可覆寫）：** 非對稱構圖與基線網格、避免膠囊標籤、專業簡報配色優先黑白藍紅、一般內容頁用淺色背景、不以 Apple 極簡或科技風為預設。
- **新增改寫示例：** 狀態清單、數據頁、研究限制（虛構資料）。
- **字型：** 依簡報類型建議，不硬性規定。

## Features

- **新建簡報：** 從來源資料與規格建立原生 PPTX。圖表、表格、流程圖是 PowerPoint 的原生物件，可直接點選編輯，不是貼圖。
- **改版既有簡報：** 在副本上做保存式編修。只改動你授權的文字或物件，並比對其餘部分有沒有被動到。
- **品質檢查（QA）：** 檢查字級、字型替換、物件重疊、版面平衡、語言標記、文字與背景的對比，並產出 JSON 報告與逐頁渲染圖。
- **資訊設計規則：** 依資料關係選圖：精確查值用表格，同單位比較用長條，時間變化用折線，假設關係用有標籤的連線。並要求記錄來源、單位與分母。
- **文案規則：** 頁面標題只命名主題，不把發現或數字寫進標題；有依據的主張放在內文下方一行。
- **八套預設色票：** 預設「米色・磚紅」；想換色時可列出全部色票並產生預覽圖，由使用者選擇。
- **插畫素材：** 內附 Open Doodles、Humaaans、Open Peeps、IRA Design 四套 SVG 素材（背景透明，PowerPoint 內可單獨移動），授權見 Third party notices。
- **三種風格：** 扁平幾何插畫（預設）、溫暖手繪插畫、簡潔正式。
- **程式繪製插畫：** 不使用生圖模型；每個物件可分開移動，可和圖表放在同一頁，也可把插畫頁與內容頁合併。
- **需求檢查：** 定好風格後列出需要的字型與套件，徵得同意才安裝。
- **內容保護：** 區分「忠實呈現／主動轉譯／深度編輯」，不得捏造數字、引文或因果。
- **字型與素材：** 製作前預檢字型，記錄素材來源與授權。

## 這是什麼

一套給 AI 代理人（Claude、Claude Code、Codex 等）讀的簡報製作規則，加上實際產生與檢查 PowerPoint 的 Python 工具。你用一般的話說需求，代理人依照這套規則寫程式、做出簡報、檢查，再交給你。

它不是獨立的應用程式，沒有操作畫面。一般使用者只需要「安裝」和「怎麼使用」兩節；想自己執行指令的人，看「進階：自己執行指令」。

**內容**

- [安裝](#安裝)
- [怎麼使用](#怎麼使用)
- [三種風格](#三種風格)
- [文字規則](#文字規則)
- [字型與套件](#字型與套件)
- [交付後要看什麼](#交付後要看什麼)
- [進階：自己執行指令](#進階自己執行指令)

## 安裝

1. 下載 [Personal_Design_Skill_v0.5.6.zip](https://github.com/o3oan/personal-design-skill/releases/download/v0.5.6/Personal_Design_Skill_v0.5.6.zip) 並解壓，得到 `personal-design/` 資料夾。
2. 把**整個資料夾**放到代理人的 skills 資料夾：

| 使用環境 | 放置位置 |
|---|---|
| Claude Code | `~/.claude/skills/personal-design/` |
| Codex | `~/.codex/skills/personal-design/` |
| 其他支援匯入 Skill 的環境 | 依該環境的匯入方式 |

3. 開一個新對話。說「用 personal-design 幫我做簡報」，代理人應該會讀取它。

入口是 `SKILL.md`，其他檔案要和它保持在同一個資料夾。代理人所在的環境若不能執行程式，仍可依規則做設計評論，但不能產生檔案或做自動檢查。

有些雲端上傳介面限制檔案數量，本下載檔有 600 多個檔案（多為插畫素材），可能無法直接上傳。

## 怎麼使用

直接用平常的話說，並附上資料。下面這些資訊越清楚，結果越接近你要的：

- 給誰看、在什麼場合（投影報告、課堂、自己閱讀）
- 想達成什麼
- 資料或原稿（以哪一版為準）
- 哪些文字、數字或頁面不能動
- 想要的風格或品牌色；機構簡報沒說會先問一次，其他情況沒說就用扁平幾何插畫

### 常見用法

| 你想做的事 | 可以這樣說 |
|---|---|
| 從資料做新簡報 | 「用附件的資料做一份 10 分鐘的進度報告，給主管看」 |
| 依大綱製作 | 「照這份大綱做簡報，課堂作業，用手繪插畫」 |
| 改版但不改字 | 「把這份簡報改成 16:9 現場版，保留原文與所有引文」 |
| 局部修改 | 「只把第 3 頁標題改成『研究方法』，其他都不要動」 |
| 只給意見 | 「只評論第 4 頁的比較圖，不要改檔案」 |
| 先討論 | 「開始之前你需要知道什麼？」 |

### 流程

1. **確認需求。** 資訊夠就直接做；缺的部分會影響成品時才問你。
2. **定風格。** 見下一節。機構簡報先問一次風格與主題色；其他簡報沒指定就直接用扁平幾何插畫。
3. **檢查字型與套件。** 有缺會說明缺什麼、用途和安裝方式，**你同意才安裝**。
4. **製作。** 圖表、表格、流程圖是 PowerPoint 原生物件。
5. **檢查。** 逐頁渲染，檢查字級、字型、重疊、對比等。
6. **交付。** 附上還沒確認或做不到的事項。

### 可以決定它能改到什麼程度

文字和版面分開決定：

| 文字 | 版面 |
|---|---|
| 照原文，一字不改 | 重新設計整體視覺 |
| 在原意內精簡、重組、圖解 | 保留原方向，調整版面與圖解 |
| 從原始資料發展架構與文字 | 只改指定的字體、對齊、間距 |

沒特別說時：定稿改版會照原文、保留視覺方向；單頁排版修正只改你指定的部分。它不會自行編造數字、引文或因果關係。

## 三種風格

| 風格 | 樣子 | 插圖放哪裡 | 適合 | 預設色票 |
|---|---|---|---|---|
| **扁平幾何插畫（預設）** | 米色底、簡單幾何色塊 | 封面、章節頁、結尾頁與內容頁 | 非機構簡報沒有指定時，含資訊類型簡報 | 米色・磚紅 |
| 溫暖手繪插畫 | 暖紙白底、手抖線條 | 同上 | 課堂作業、個人分享，想活潑一點的工作簡報 | 暖紙白 |
| 簡潔正式 | 開放式編輯排版，靠留白與對齊 | 不放情境插畫 | 指定要正式、不要插畫時 | 黑藍紅 |

![手繪插畫風格：同樣三頁](examples/06-sketch-style.png)

*和上方扁平樣張相同的場景，改用手繪風格。*

### 哪一頁會放插圖

| 這頁在講 | 呈現 |
|---|---|
| 分類、角色、服務類型 | 一類畫一個物件 |
| 流程、步驟、分工 | 物件加箭頭 |
| 狀態、資格、進度 | 圖上樣式配圖例 |
| 架構、關係、案例 | 物件代表實體，連線代表真實關係 |
| 數值比較、趨勢、查數字 | 原生圖表或表格；旁邊有空間且與主題有關才加插圖 |
| 圖幫不上忙 | 不放 |

這是代理人依規則做的判斷，不是程式自動決定，不同次製作可能不完全一樣。想先確認的話，請它「先列出每頁要放什麼圖」。

### 可以移動和修改什麼

- 每個物件可以分開移動。
- 扁平幾何的物件是 PowerPoint 原生圖形，可逐塊改色。
- 手繪風格的物件是一張手繪圖加文字，可整個移動、改文字，**不能單獨改圖裡某一塊的顏色**。
- 標題與說明是一般的 PowerPoint 文字。

整份簡報只用一種風格。想換顏色時可以說「讓我看其他色票」，或直接給品牌色。

## 文字規則

代理人寫或改簡報文字時，預設照下面的規則。你另有要求時以你的要求為準；標示照原文的定稿和引文不會被改。

**標題只寫這頁在談什麼**

| 不這樣寫 | 改成 |
|---|---|
| 三項指標都高於去年同期 | 上半年服務規模 |
| 6 月單月 13 場新高 | 各月份場次 |
| 三個步驟 | 後續工作 |

年份、期別、正式名稱用來辨識主題時可以留在標題。

**結論放在內文最下方**
- 需要下結論時才寫，通常每頁一行，要有資料支持，限制條件一起保留。

**用字**
- 簡報以關鍵字和短語為主；自己閱讀的版本、理論解釋或重要例外可用完整句。
- 繁中任務使用台灣用語。
- 不為了湊數寫「三大」「三項」；會影響理解的數量、分母、單位要保留。
- 寫具體做了什麼、看到什麼，不用「全面提升」這類空泛說法。
- 「下一步」寫出動作、對象或要交的東西。
- 不把場次、人次這類數量寫成成效；流程順序不等於因果。
- 同一件事不在標題、圖表、旁註重複講。
- 列點、段落、表格或圖表，依資料之間的關係決定。

**圖表上的文字** 仍要交代必要的時間、單位、分類和比較基準。

**字級與字型（16:9 現場投影）**
- 封面 40、內頁標題 28、內文與註記 20 pt；最小 20 pt。手繪風格的封面與章節頁標題用 40 pt。
- 一份簡報最多三種字型。
- 淺色背景不用淺色字，深色背景不用深色字。

**斷行**
- 渲染後逐頁看：末行只剩一兩個字、名稱或數字與單位被拆開、標點跑到行首，都要處理。
- 處理順序是調整文字框或版面、手動斷行、在允許範圍內精簡、分頁；不把字縮到最小字級以下。

標題寫得好不好由人判讀，工具不會自動判定。完整條文見 ZIP 內的 `profiles/zh-tw-editorial.md` 與 `references/process-rules.md`。

## 字型與套件

字型和 Python 套件**不包含在下載檔裡**。缺的時候代理人會先問你。

| 字型 | 用在 | 官方下載 |
|---|---|---|
| 源泉圓體 TW | 手繪插畫的預設；不用於需要搜尋文字的 PDF | [gensen-font](https://github.com/ButTaiwan/gensen-font/releases/tag/v2.100) |
| 思源黑體 TC | 簡潔正式的預設、扁平幾何的內文；資訊多的工作簡報、要能搜尋文字的 PDF | [source-han-sans](https://github.com/adobe-fonts/source-han-sans/releases/tag/2.005R) |
| 思源宋體 TC | 扁平幾何的標題；封面、人文主題 | [source-han-serif](https://github.com/adobe-fonts/source-han-serif/releases/tag/2.003R) |

字型依簡報類型建議，不是硬性規定；你指定或情境需要時可以改用其他字型。簡潔正式預設用思源黑體 TC。

另需 Python 3、LibreOffice 與 Poppler（用來渲染檢查），安裝指令見下方。

## 交付後要看什麼

自動檢查不能判斷「好不好看」，也無法代替你核對內容。請打開 PowerPoint 看一次：

- 數字、名稱、引文是否正確
- 有沒有奇怪的斷行或字被換掉
- 插畫是否遮到文字

要修改就直接說哪一頁、哪裡、想怎樣。

## 進階：自己執行指令

以下給想在終端機操作的人。指令都在 `personal-design/` 資料夾內執行。

需求：Python 3。已測試 3.12 與 3.15。完整渲染另需 LibreOffice 與 Poppler。

**macOS（Homebrew）**

```bash
brew install cairo poppler
brew install --cask libreoffice
brew install --cask font-noto-sans-cjk-tc
```

```bash
curl -L -o Personal_Design_Skill_v0.5.6.zip \
  https://github.com/o3oan/personal-design-skill/releases/download/v0.5.6/Personal_Design_Skill_v0.5.6.zip
unzip Personal_Design_Skill_v0.5.6.zip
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

`doctor` 會列出缺少的工具與字型。全部測試通過約需 1 分鐘。

**產生範例簡報（6 頁）**

```bash
python -B examples/quickstart_deck.py ../demo-project
python -B scripts/workflow.py build ../demo-project/deck-spec.json --root ../demo-project --outdir ../demo-out
```

輸出資料夾必須是尚未存在的新資料夾。成品是 `demo-out/deck.pptx`，另有 `qa.json` 與 `renders/` 逐頁圖。規格怎麼寫見 ZIP 內的 `references/spec-quickstart.md`。

**插畫樣張**

```bash
python -B scripts/style_preflight.py --style flat
python -B examples/flat_vector_deck.py ../flat-sample.pptx
python -B examples/warm_content_deck.py ../sketch-sample.pptx
```

這兩個指令畫的是固定的市集示範內容。換成你的主題需要另外寫繪圖程式，一般請代理人寫。畫法見 ZIP 內的 `references/illustration-flat.md` 與 `references/illustration-warm-vector.md`。

**更換色票**

```bash
python -B scripts/workflow.py palettes --preview palettes.png
```

列出全部色票的色碼與適用情境，並產生預覽圖。選定後，在規格程式裡建立 `Deck(project, font, palette='色票 id')`。

**手繪風格的封面、章節頁與結尾頁**

需要源泉圓體 TW（或改用思源黑體 TC、思源宋體 TC）。先檢查缺什麼，再產生三頁範例並併入內容簡報：

```bash
python -B scripts/style_preflight.py --style illustrated
python -B examples/warm_vector_deck.py ../art.pptx
python -B scripts/merge_decks.py ../demo-out/deck.pptx ../art.pptx ../merged.pptx --order A1,C1,C2,C3,A2,C4,C5,C6,A3
```

**這些指令只會畫出固定的範例**（閱讀與筆記主題的書、紙張和杯子）。執行時不需要 AI，因為畫圖的程式已經寫好。換成其他主題需要另外寫繪圖程式：請代理人依你的主題寫，或自己照 `examples/warm_vector_deck.py` 寫各物件的座標。

`A` 是插畫頁、`C` 是內容頁，數字是原檔頁次；每一頁都要列一次。畫法與限制見 ZIP 內的 `references/illustration-warm-vector.md`。扁平幾何的插畫頁也能用同一方式合併；要放在圖表同一頁時，改用 `FlatDeck.open()`（見 `references/illustration-flat.md`）。

**檢查成品**

```bash
python -B scripts/qa_engine.py ../merged.pptx --fresh-render ../check-render --out ../check.json
```

`check-render/` 是逐頁圖，`check.json` 是檢查結果。結束代碼 3 代表需要人看過，不是失敗。

**比對兩個版本**

```bash
python -B scripts/compare_versions.py ../舊版.pptx ../新版.pptx
```

**只改一段既有文字**

```bash
python -B scripts/powerpoint_text_edit.py -h
```

需要原檔的 SHA-256、頁面與物件編號、舊字和新字；一般請代理人代做即可。原檔不會被覆蓋。

**自訂風格偏好**

參考 `profiles/custom-profile.example.md` 寫一段自己的偏好（字型、字級、語氣等），放在專案資料夾，下指令時指定使用。它不能關閉事實完整性、素材權利與品質檢查。

## Examples

以下案例都是用本版套件實際產生的結果，資料為合成示範資料。

### 1. 從零製作 6 頁簡報

由一份 Python 規格建出（不含插畫風格）：封面、關鍵數字、重點月份以強調色標示的長條圖、對照表、流程圖與結尾頁。圖表、表格與流程圖都是原生物件，可在 PowerPoint 裡直接編輯；頁面標題只命名主題，有依據的主張放在內文下方一行，字級用 40／28／20，只有一個強調色。QA 沒有失敗項，只有需人工看圖的版面提醒（結尾頁與封面本來就稀疏）。

![6 頁簡報](examples/01-new-deck-6-pages.png)

### 2. 換色票

預設是「米色・磚紅」。要換色時，Skill 會列出全部色票和預覽圖，由你選擇，不會替你決定。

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
- 避免無資訊功能的漸層、發光、玻璃擬態、裝飾性幾何與泛濫圖示。插畫要幫忙說明內容，不用來代替資料。
- 一般內容頁用淺色背景；深色背景留給封面、章節頁與 Q&A、致謝頁。淺色背景不用淺色文字。
- 內容與視覺權限分開選擇：先決定能不能改文字，再決定能改多少視覺。
- 機器檢查不能代替人工複核。工具輸出永遠標示 G1–G4 需獨立審查，沒有「自動通過設計」。作者本人不能替自己簽 PASS。

細則見 ZIP 內的 `SKILL.md`、`profiles/editorial-visual.md` 與 `PUBLIC_RULES_OVERVIEW.md`。

## Compatibility

| 環境 | 狀態 |
|---|---|
| macOS（Apple Silicon）、Python 3.12、LibreOffice 渲染 | 已測試：v0.5.6 通過 278 項測試，範例建置與渲染通過；Python 3.15 僅在 v0.5.2 測過 |
| Microsoft PowerPoint for Mac（繁體中文介面） | 已測試（v0.5.4 樣張，v0.5.6 未重測）：扁平與手繪樣張可開啟；扁平物件可拖動、改色；圖表與插圖同頁可開啟；SVG 插畫素材可「轉換成圖形」 |
| 用 python-pptx 讀取、修改、存檔 | 已測試 |
| 代理人只讀 Skill 文件、自行完成整個流程 | v0.5.2 測過兩次；v0.5.4 的插畫風格尚未用全新主題測過 |
| Windows、Linux | 未驗證 |
| 其他 PowerPoint 版本、Keynote、Google 簡報 | 未驗證 |
| 沒有預先安裝思源黑體、源泉圓體時的行為 | 未驗證 |

## Limitations

- 套件不附字型與 Python 依賴。字型與系統工具須另行安裝並遵守各自授權。PyMuPDF 為 AGPLv3 或商業授權，CairoSVG 為 LGPLv3。
- 主要為繁體中文工作流程設計，其他語言需自行設定語言標籤並檢查字型涵蓋。
- 目前不是「貼上文字就產生簡報」的一鍵工具：代理人需要依資料寫一份 Python 規格。模板提供乾淨的骨架，簡報有沒有節奏與設計感，仍取決於內容安排、圖表選擇與是否適合放插畫。
- 檢查是本地機器檢查，不能判斷「設計得好不好」。PowerPoint 動畫、播放效果仍須在目標程式確認。文字對比檢查只涵蓋明確指定的文字顏色。
- 程式繪製的插圖好不好看取決於代理人當次寫的繪圖程式；工具只檢查重疊與對比。
- 內附的第三方插畫素材為手繪或扁平風格，不適合所有正式場合。IRA Design 素材使用 CSS 樣式，Compiler 路徑不支援，需走直接製作路徑；少數其他檔案含 Compiler 不支援的結構，會報明確錯誤。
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

[Personal_Design_Skill_v0.5.6.zip](https://github.com/o3oan/personal-design-skill/releases/download/v0.5.6/Personal_Design_Skill_v0.5.6.zip)（約 7 MB，701 個檔案）。解壓後保留完整的 `personal-design/` 資料夾，`SKILL.md` 是入口，內附 README 說明設定、依賴與本機檢查。

SHA-256：`ab2b3a8cd9775209c997aad62d4c983bf122d0f7f3ea8bb4fd3d202ebae37777`

ZIP 內含四套第三方 SVG 插畫素材，授權見 [Third party notices](THIRD_PARTY_NOTICES.md)；不含字型、Python 依賴與本地驗收用的 PPTX/PDF。此版的 ZIP 已核對逐檔 SHA-256，並在 macOS 上通過完整測試（見 Compatibility）。舊版 [v0.5.5](https://github.com/o3oan/personal-design-skill/releases/tag/v0.5.5)、[v0.5.4](https://github.com/o3oan/personal-design-skill/releases/tag/v0.5.4)、[v0.5.3](https://github.com/o3oan/personal-design-skill/releases/tag/v0.5.3)、[v0.5.2](https://github.com/o3oan/personal-design-skill/releases/tag/v0.5.2)、[v0.5.1](https://github.com/o3oan/personal-design-skill/releases/tag/v0.5.1) 與 [v0.5.0](https://github.com/o3oan/personal-design-skill/releases/tag/v0.5.0) 仍可下載。
