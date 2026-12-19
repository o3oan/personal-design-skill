# Personal Design · v0.5.0-public-beta.2

Copyright (c) 2026 Anna. The code and documentation in this package are licensed under the [MIT License](LICENSE). Third party dependencies and fonts have separate terms; see [Third party notices](THIRD_PARTY_NOTICES.md).

將來源材料製成可編輯的簡報，也可針對既有簡報改版、局部精修或評論。從資料關係決定構圖：比較需要共同基準，精確查值需要清楚的欄列，假設關係需要可辨認的連線。以留白、精確對齊與字體層級建立節奏，保留會影響判讀的限制、單位與來源。

## 開始使用

解壓後保留完整的 `personal-design/` 資料夾；[SKILL.md](SKILL.md) 位於根目錄，profiles、references、config、schemas、scripts、examples、tests 與它同層。在允許匯入 Skill 的環境依該環境的操作方式選取套件；無法執行程式時，仍可依入口及 references 做設計評論，記錄無法完成的實作檢查。

可直接指定「將附件中的定稿改成 16:9 現場簡報，保留原文與所有引文」或「只評論第 4 頁的比較圖」。新建案以 Compiler 優先。單一特殊頁走 Hybrid；整體構圖超出前兩者時走 Controlled Direct。現有檔案採保存式編修。操作與證據要求見[製作指引](references/production.md)。

## 在本機測試

使用可執行 Python 的環境。依[依賴清單](requirements.txt)另行準備套件。完整自動渲染需 LibreOffice 及 Poppler；字型盤點依平台使用 fontconfig 或本機目錄。平台探測的 optional_font_inventory 另列選配字型，專案建置只預檢實際選用字型。這些工具與字型皆需另備。從 Skill 根目錄執行：

```sh
python -B scripts/workflow.py verify-package
python -B scripts/platform_probe.py --target other
python -B examples/compiler_fixture.py ../demo-build
```

範例會在新的 demo-build 目錄生成合成來源、規格、PPTX 及讀回報告。這個工程範例可用於檢查編譯與原生物件；正式交付仍須使用實際來源、選用字型預檢及 G1–G4。若目標程式會另存或播放檔案，還需以該程式檢查。套件完整性、Python 工具及合成案例是本機測試範圍。各主機的帳戶啟用、Windows／Linux 實機、PowerPoint 互動與播放尚未完成候選版驗收。

## 自訂風格

在任務中指定[自訂 profile 範例](profiles/custom-profile.example.md)那樣的專案文字檔即可。明確要求可改寫 Default；Core 涵蓋來源、權限、素材權利與驗收。繁中工作可將環境變數 `PERSONAL_DESIGN_LOCALE` 設為 `zh-TW`，其他語言使用實際語言標籤。語言標籤、字型涵蓋與實際渲染是不同檢查。

Python 製作與字級檢查工具預設採用 [16:9 現場投影 preset](config/presets/live-presentation.json)。其中 20 pt 是該設定啟用後對所有自編文字的最低值；40／28／20 是角色起點。用正文 20–24 pt 的一致尺度、約三種字級及圖解線寬 2.5 pt 起稿，封面可有獨立尺度。其他媒介先確定閱讀條件，在專案中記錄適合的尺度與角色值。

需要讓工程工具套用不同門檻時，在套件外建立 JSON，例如 `{"minimum_pt":16,"body_pt":18,"preferred_size_count":4,"diagram_line_pt":1.75}`。將 `PERSONAL_DESIGN_DEFAULTS` 設為該檔路徑，再啟動製作及所有 QA 命令；同一案各步使用相同設定。另可設定 `maximum_family_count`。cover_pt、title_pt、note_pt 與 body_range_pt 是供作者參考的起點；builder 的文字物件若省略 pt 會採用 body_pt。封面、標題及註記可在物件規格明訂字級。這個檔案僅接受列出的數值鍵。驗證時以相同設定另啟 Python 程序。

## 字型與平台

思源黑體 TC、源泉圓體 TW、思源宋體 TC 都是候選字型。黑體與圓體可任標題及正文；宋體正文請檢查投影與閱讀效果。套件未附字型。未來若另取得有權使用的相容 Font Pack，可用 [Font Pack 工具](scripts/font_pack.py) 的 verify 命令指定解壓目錄及可信 manifest SHA-256。安裝須另有裝置與字型範圍的同意，並重新檢查字形與渲染。外部字型及依賴各有授權條件。
