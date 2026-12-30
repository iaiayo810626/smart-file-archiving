# 智慧檔案歸檔技能（通用分享版 `smart-file-archiving`）

一套可分享給任何人使用的 **Antigravity 全域技能**，讓每位使用者都能**自選「待歸檔來源資料夾」與「歸檔目標資料夾」**（支援本機磁碟、Box Drive、OneDrive、Google Drive 或 NAS），並由 AI 實際讀取檔案內容、比對目標目錄既有命名與分類風格，經確認後安全完成歸檔。

---

## 核心特色

1. **個人路徑全自訂（首次使用自動引導）**
   - 第一次說「幫我歸檔」時，若本機尚未建立 `config.json`，AI 會主動詢問並引導設定你的**來源資料夾**、**目標資料夾**、**排除資料夾**與**歸檔偏好**，完全免手寫設定檔。
   - 個人設定 `config.json` 與 `資料夾地圖.md` 預設受 `.gitignore` 保護，不外洩個人路徑或公司內部目錄資訊。
2. **實際讀取內容，不只看檔名**
   - **PDF／圖片**：直接視覺判讀內容（品名、對象、編號／條碼、簽章與用印狀態）。
   - **Excel／Word／PowerPoint**：免開啟 Office 直接解析內部文字與工作表內容，速度快且不鎖檔。
3. **掃描檔／檔名不清自動按原風格命名**
   - 遇到如 `20261221113650-0001.pdf`、`SCAN_001.pdf` 等未改名的檔案，會自動參照目標資料夾既有檔案命名慣例，在確認清單中直接提議最貼合的新檔名。
4. **安全防呆紅線**
   - **先預覽確認再動作**：未經同意絕不複製、移動、改名、覆蓋或建資料夾。
   - **同名衝突不覆蓋**：主動比對新舊檔修改時間、大小與內容差異，由你決定改名並存、建子資料夾、覆蓋或略過。
   - **預設保留原檔＋`(已歸檔)` 標記**：複製並核對檔案大小一致後，來源原檔不刪除，僅標記 `(已歸檔)`，日後自動略過（同時相容半形 `(已歸檔)` 與全形 `（已歸檔）`）。

---

## 目錄結構

```text
smart-file-archiving/
├── SKILL.md               # Antigravity 通用歸檔技能核心流程 (SOP)
├── config.example.json    # 個人設定檔範本（實際使用會在本機產生 config.json）
├── README.md              # 本說明文件
└── .gitignore             # 排除個人 config.json、資料夾地圖與暫存檔
```

---

## 安裝方式（給收到的同事／朋友）

### 1. 下載技能資料夾並放進 Antigravity 全域技能目錄

#### 方法一：網頁下載 ZIP（免安裝 Git，最簡單）
1. 在本頁右上角點選綠色 **`<> Code`** → **`Download ZIP`**。
2. 解壓縮後，將資料夾名稱改為 **`smart-file-archiving`**（移除 `-main` 後綴）。
3. 將整個資料夾放到以下路徑：
   - **Windows**：`C:\Users\<你的使用者名稱>\.gemini\config\skills\smart-file-archiving`
   - **macOS / Linux**：`~/.gemini/config/skills/smart-file-archiving`

#### 方法二：使用 Git Clone（開發者適用）
```powershell
# Windows PowerShell
git clone https://github.com/iaiayo810626/smart-file-archiving.git "$env:USERPROFILE\.gemini\config\skills\smart-file-archiving"
```

> 放置完成後，確認裡面直接包含 `SKILL.md`（路徑為 `...\skills\smart-file-archiving\SKILL.md`），重新開啟或開新對話即可自動生效。

### 2. 開始使用（首次自動引導）
打開 Antigravity 任意新對話，直接輸入：
> 「幫我歸檔」

系統偵測到尚未建立 `config.json` 時，會依序引導你完成：
1. 指定「待歸檔來源資料夾」路徑（建議在裡面按專案／案件建立分類子資料夾）
2. 指定「歸檔目標資料夾」路徑（本機或雲端同步資料夾皆可）
3. 勾選要排除不歸檔的資料夾（如 `下載`、`暫存`）
4. 確認偏好（預設：複製並保留原檔加 `(已歸檔)`、先預覽再動作、自動建立資料夾地圖）

完成後就會自動存下你的專屬 `config.json` 並掃描建立初始「資料夾地圖」，之後每次只要把檔案丟進來源資料夾，說一聲「**幫我歸檔**」即可！

---

## 設定檔欄位說明（`config.example.json`）

| 欄位 | 說明 | 預設值 |
|---|---|---|
| `source_dir` | 待歸檔來源資料夾（裡面放案件分類子資料夾） | 首次使用自選 |
| `target_dir` | 歸檔目標資料夾（本機／Box／OneDrive／Google Drive） | 首次使用自選 |
| `excluded_target_folders` | 目標區內不應歸入檔案的資料夾名稱清單 | `["下載", "暫存", "未分類"]` |
| `folder_map_path` | 資料夾地圖 Markdown 保存路徑 | `<source_dir>\資料夾地圖.md` |
| `archive_mode` | `copy_and_mark`（複製＋原檔標記，推薦）或 `move`（直接移動） | `"copy_and_mark"` |
| `keep_empty_source_folders` | 歸檔後是否保留來源分類空資料夾 | `true` |
| `archived_marker` | 歸檔後加在來源原檔名上的標記 | `"(已歸檔)"` |
| `skip_markers` | 盤點時自動略過的檔名標記清單 | `["(已歸檔)", "（已歸檔）"]` |
| `confirm_before_execute` | 執行前是否必先列出預覽清單等待確認 | `true` |
| `conflict_policy` | 同名檔案處理原則（`ask`＝必先比對差異由使用者決定） | `"ask"` |
| `smart_rename_unclear_files` | 遇到檔名不清／掃描檔時是否主動依原風格提議改名 | `true` |
| `propose_new_subfolder` | 找不到對應子資料夾時是否依既有風格提議新建 | `true` |

---

## 常用口語指令範例

- **日常歸檔**：`幫我歸檔`
- **掃描檔智慧改名歸檔**：`幫我歸檔，這次檔名還沒改，請幫我看內容照目標資料夾風格命名`
- **修改個人路徑或規則**：`修改歸檔設定，我想換目標資料夾／新增排除資料夾`
- **更新資料夾地圖**：`幫我重新掃描目標區並更新資料夾地圖`

---

## 版本紀錄

- **`v1.0` (2026-12-30)**
  - 首版通用分享版：支援個人自選來源與目標資料夾、首次互動引導產生本機 `config.json`。
  - 完整保留內容判讀（PDF／圖片／Office XML）、同名衝突比對、掃描檔按風格智慧命名、預覽確認與 `(已歸檔)` 原檔保留機制。
