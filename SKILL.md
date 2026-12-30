---
name: smart-file-archiving
description: >-
  Shareable Antigravity skill to intelligently archive files from a user-chosen
  staging/source folder into a user-chosen destination folder (local drive, Box,
  OneDrive, Google Drive, or NAS). Supports interactive first-run path setup,
  content-based classification (PDF, images, Excel, Word), naming-style
  matching for unclear/scanned filenames, conflict inspection, and preview-first
  confirmation. Use when the user asks to archive, file, or organize pending
  documents (歸檔、整理待歸檔資料夾、設定歸檔路徑).
---

# 智慧檔案歸檔技能（通用分享版 SOP）

本技能讓每位使用者皆可**自訂「待歸檔來源資料夾」與「歸檔目標資料夾」**，透過讀取檔案實際內容、比對目標目錄既有風格，在人工確認預覽清單後安全完成歸檔。

---

## 階段 0：讀取個人設定（首次使用自動引導）

設定檔路徑為本技能目錄下的 `config.json`（不進版控，僅存於使用者本機；格式範本見 [config.example.json](./config.example.json)）。

### 若 `config.json` 不存在（首次使用）或使用者要求「修改歸檔設定」：
請先引導使用者完成以下設定（一次問重點、不要讓使用者手寫 JSON）：

1. **待歸檔來源資料夾（`source_dir`）**
   - 例如：`C:\Users\<帳號>\Desktop\檔案轉移區` 或任何暫存整理資料夾。
   - 說明：使用者可在來源資料夾下建立分類子資料夾（資料夾名稱即代表專案／案件名稱），將待歸檔檔案放入其中。
2. **歸檔目標資料夾（`target_dir`）**
   - 例如：本機磁碟、Box Drive、OneDrive、Google Drive 或 NAS 同步目錄。
3. **驗證兩個路徑皆可存取**，並快速列出 `target_dir` 第一層子資料夾，詢問使用者：
   - 有哪些子資料夾要**排除不當作歸檔目標**（例如 `下載`、`暫存`、`未整理` 等）？
4. **確認作業偏好**（皆提供安全預設值，使用者確認即可）：
   - **歸檔方式（`archive_mode`）**：
     - `copy_and_mark`（預設推薦）：**複製**至目標資料夾，**保留來源原檔**並於檔名加上 `(已歸檔)` 供日後自動略過，且保留空分類資料夾。
     - `move`（選用）：直接移動檔案至目標資料夾（來源端不留檔）。
   - **資料夾地圖保存位置（`folder_map_path`）**：預設於 `source_dir` 根目錄建立 `資料夾地圖.md`（自動略過不歸檔），方便日後快速定位。
   - **同名衝突處理（`conflict_policy`）**：預設 `ask`（絕不自動覆蓋，必先比對時間、大小與實質內容差異供選擇）。
   - **檔名不清智慧重命名（`smart_rename_unclear_files`）**：預設 `true`（遇到掃描流水號等檔名，主動依內容與目標資料夾風格提議重命名）。
   - **缺少子資料夾時（`propose_new_subfolder`）**：預設 `true`（依既有結構與命名慣例提議新建子資料夾）。
5. 將使用者確認後的設定寫入本技能目錄的 `config.json`。
6. 對 `target_dir`（排除指定資料夾後）進行**有限深度（Depth 2）掃描**，產生初始 `資料夾地圖.md`（避免對雲端同步磁碟執行無上限遞迴掃描造成超時）。

---

## 階段 1：盤點待歸檔檔案與參考資料夾地圖

1. 讀取 `config.json` 取得 `source_dir`、`target_dir`、`excluded_target_folders`、`folder_map_path` 與各項規則。
2. 優先讀取 `folder_map_path` 指定的資料夾地圖以快速掌握目標結構；**切勿每次歸檔都對整個目標磁碟做無限遞迴掃描**。
3. 掃描 `source_dir` 內的所有待歸檔檔案，並**自動略過**：
   - 檔名包含 `skip_markers` 中任一標記的檔案（預設同時略過半形 `(已歸檔)` 與全形 `（已歸檔）`）。
   - 資料夾地圖檔本身（如 `資料夾地圖.md`）與系統隱藏暫存檔（`desktop.ini`、`Thumbs.db`、`.DS_Store`、`~$*`）。
4. 若沒有任何新的待歸檔檔案，清楚回報目前沒有待處理檔案並結束。

---

## 階段 2：實際讀取內容並比對目標目錄

1. **務必實際讀取每個待歸檔檔案的內容**，不可只憑檔名猜測：
   - **PDF／圖片**：直接以 `read_file` 視覺檢視內容（注意品名、客戶／廠商名、編號／條碼、日期／效期、簽名與用印狀態）。
   - **Office 檔案（`.xlsx` / `.docx` / `.pptx`）**：
     - Windows PowerShell 可直接用 `System.IO.Compression.ZipFile` 讀取內部 XML（`.xlsx` 讀 `xl/workbook.xml` 與 `xl/sharedStrings.xml`；`.docx` 讀 `word/document.xml`），免啟動 Office、速度快且不鎖檔。
     - macOS / Linux 可用 Python `zipfile` + `xml.etree.ElementTree` 以相同方式解析。
   - **純文字／CSV／Markdown**：直接讀取內容。
   - 若遇到加密檔、損毀檔或無法判讀的專有格式，誠實標註並詢問使用者。
2. 依據來源分類資料夾名稱、檔案內容與資料夾地圖，鎖定候選目標專案目錄，並**即時掃描該候選目錄**（含既有檔案與子資料夾），確認：
   - 是否存在**同名檔案衝突**。
   - 目標資料夾的**既有檔名風格**（例如日期位置、公司名、`(已簽)`／`(回簽)`／`(完稿)` 等標記）。
   - 目標資料夾的**子資料夾分類層級**（例如依年度 `20261231止`、依日期 `YYYYMMDD`、依類別 `合約`／`報價`／`設計`）。
   - 嚴格避開 `excluded_target_folders` 中的任何資料夾。

---

## 階段 3：產出歸檔預覽清單（必經確認）

**未獲使用者明確同意前，絕不執行複製、移動、改名、覆蓋或建立資料夾。**

整理清晰易讀的預覽表格回報給使用者，內容包含：
- 來源檔案路徑、大小、修改時間
- 建議目標資料夾路徑、建議目標檔名與內容判斷依據
- 若遇到以下情境，明確列出選項請使用者決定：
  1. **同名檔案衝突**：絕不自動覆蓋。列出新舊檔的修改時間、檔案大小與**實際內容差異**（例如是否新增簽名、版本或解析度差異），提供選項（改名並存、依既有風格新建子資料夾、覆蓋、略過）。
  2. **找不到完全對應的現有子資料夾**（新年度、新品項、新日期版本）：若 `propose_new_subfolder` 為 `true`，依既有子資料夾風格提議新建名稱（若同層有同年度／同批檔案可順便整理，亦可作為選項提出）。
  3. **檔名不清／未修改之原始檔名**（如掃描機流水號 `20261221113650-0001.pdf`、`SCAN_001.pdf`、`IMG_xxxx` 等）：若 `smart_rename_unclear_files` 為 `true`，主動依讀取內容與目標目錄既有風格，提議「按原風格重設之目標檔名」。

---

## 階段 4：執行歸檔、驗證與維護地圖

獲得使用者明確確認後，依核准方案逐檔執行：

1. **防誤覆蓋檢查**：除非使用者明確同意覆蓋，否則寫入前必先檢查目標路徑不可存在同名檔。
2. **依 `archive_mode` 執行**：
   - **`copy_and_mark` 模式（預設）**：
     1. 將檔案**複製**至目標資料夾（目標端使用核准檔名，**不加 `(已歸檔)` 標記**）。
     2. **大小驗證**：核對目標檔與來源檔的位元組大小完全一致。
     3. **來源端保留並標記**：**絕不刪除原檔**，將來源檔案改名於副檔名之前加上 `archived_marker`（例如 `原檔名(已歸檔).pdf`），並保留所有分類資料夾。
   - **`move` 模式（僅在使用者選擇此模式時）**：
     1. 先複製並驗證檔案大小一致後，再移除來源檔案（確保跨磁碟／雲端同步區不因中斷而遺失檔案）。
     2. 依設定決定是否保留空分類資料夾（預設保留）。
3. **結果回報與地圖更新**：
   - 回報每個檔案的最終目標路徑、來源端狀態與檔案大小驗證結果。
   - 若本次新建了重要分類／專案子資料夾，同步更新 `資料夾地圖.md`，讓日後定位更快速精準。
