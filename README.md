# OpenCC Plus

基於官方 [BYVoid/OpenCC](https://github.com/BYVoid/OpenCC) 詞庫與設定格式打造的高速多執行緒繁簡轉換工具（單一靜態執行檔 `opencc-plus.exe`，同時支援圖形介面與命令列）。

> 方案計畫由 **Muse** 草擬；邏輯程式碼、圖示、編譯與說明文件 **100% 由 Antigravity 自主生成**。

---

## 介面預覽

### 檔案轉換
![檔案轉換介面](docs/screenshot_file_convert.png)

### 文字轉換
![文字轉換介面](docs/screenshot_text_convert.png)

---

## 主要特色

- **直接沿用官方詞庫**：放入官方 OpenCC 的 `bin/` 資料夾即可直接讀取 `../share/opencc/` 的 `.ocd2` 與 `.json` 設定，不需另行維護詞庫。
- **相容 OpenCC 1.4.2 以上**：同時支援新版 `jieba_merged.ocd2` 與 1.4.2 舊版 `.utf8` 結巴詞典檔（`jieba.dict.utf8` / `hmm_model.utf8` / `user.dict.utf8`）。
- **多核心高速串流**：512 KB 智慧分塊平行處理，速度較官方單執行緒版本提升數倍至十倍以上（依模式與核心數而定）。
- **修正官方分段斷詞問題**：以換行、標點與詞邊界保護切塊，避免官方 1 MB − 16 字切塊造成如「乾坤 → 干坤」之誤轉；全程 Binary I/O 保留原始 LF / CRLF 換行格式。
- **雙模式單一執行檔**：
  - **圖形介面（雙擊開啟）**：
    - **檔案轉換**（暖米＋深青綠）：上方顯示目標路徑（過長自動中間 `...` 省略），瀏覽或拖放自動切換左側資料夾清單；支援 `Ctrl`/`Shift` 多選、自動偵測編碼（含日文常用編碼與無 BOM UTF-16）、預覽（部分內容）與重新整理，輸出自動加 `_模式` 後綴不覆蓋原檔（新產生檔案以淡綠底色標示）。
    - **文字轉換**（霧藍＋灰藍）：雙欄純文字轉換（貼上上限 4 MB、禁貼圖片；即時轉換、差異高亮與候選字皆預設關閉），左右皆有複製按鈕、`/` 分詞檢視（僅 Jieba 模式開放，上限 200 KB）與一對多 **候選字**（上限 200 KB，點擊底線高亮字詞可切換候選），耗時以秒數顯示。
    - **紀錄檔格式（`opencc-plus.log`）**：僅紀錄檔名與耗時（不含引擎欄位與完整路徑），格式為 `[時間] 模式 | 輸入檔名 -> 輸出檔名 (N bytes) | X.XX s | OK/FAIL/CANCEL`，取消勾選「紀錄」即停止寫入。
    - **最近 6 次（MRU）快捷列**，一鍵切換常用模式；內建額外 `*` 結巴模式以藍色標示（如 `t2s_jieba`、`tw2s_jieba`、`hk2s_jieba`）；設定與關於視窗皆為模態對話框。
    - 支援 **繁體中文 / 简体中文 / English** 三語介面，圖示與字體隨系統 DPI 縮放。
  - **命令列（帶參數啟動）**：相容官方 `opencc.exe` 常用參數，且 **CLI 模式絕不讀取 `opencc-plus.ini`**。
- **純讀取偵測官方版本**：介面右下角僅透過 Windows 版本資源 API 讀取同目錄 `opencc.exe` 版本與日期，**不會在背景執行 `opencc.exe`**。
  - 有 `opencc.exe`＋詞庫：顯示 `詞庫: OpenCC <版本> (<日期>)`，可正常轉換。
  - 無 `opencc.exe`＋有詞庫：顯示 `詞庫: <日期>`，仍可正常轉換。
  - 無詞庫（無論有無 `opencc.exe`）：顯示 `未偵測到 OpenCC 詞庫`，並停用 `開始轉換`／`立即轉換` 按鈕。

---

## 安裝與使用

1. 下載並解壓官方 [OpenCC](https://github.com/BYVoid/OpenCC/releases) Windows 攜帶版（建議 1.4.2 以上）。
2. 將 `opencc-plus.exe` 放進官方 OpenCC 的 `bin/` 資料夾內。
3. **雙擊啟動**：進入圖形介面（`檔案轉換` / `文字轉換`）。
4. **命令列啟動**：例如：
   ```bat
   opencc-plus.exe -c tw2sp_jieba.json -i input.txt -o output.txt
   ```

### CLI 參數說明

與官方 `opencc.exe` 參數相容（且 **CLI 模式絕不讀取 `opencc-plus.ini`**），並額外提供 `-j`／`--threads` 與 `--chunk-kb` 控制多執行緒平行化；圖形介面的分詞檢視以 `/` 分隔顯示，而 CLI `--segmentation` 則與官方相同輸出 JSON。

| 參數 | 來源 | 說明 |
|---|---|---|
| `-c`, `--config <file>` | 官方相容 | 指定設定檔（如 `tw2sp_jieba.json`） |
| `-i`, `--input <file>` | 官方相容 | 輸入檔案路徑（未指定時讀 `stdin`） |
| `-o`, `--output <file>` | 官方相容 | 輸出檔案路徑（未指定時寫 `stdout`） |
| `--path <dir>` | 官方相容 | 額外搜尋設定與詞庫的資料夾 |
| `--in-place` | 官方相容 | 直接覆寫原輸入檔 |
| `--from-encoding`, `--encoding <enc>` | 官方相容 | 指定輸入編碼（預設自動偵測） |
| `--to-encoding <enc>` | 官方相容 | 指定輸出編碼（預設同輸入編碼） |
| `--include-tofu-risk-dictionaries` | 官方相容 | 啟用擴充字（豆腐字風險字典） |
| `--segmentation` | 官方相容 | 逐行輸出分詞結果 JSON（與 `--inspect`／`--ambiguities` 互斥） |
| `--inspect` | 官方相容 | 逐行輸出各階段轉換詳情 JSON |
| `--ambiguities` | 官方相容 | 輸出多義候選 JSONL（`def`／`lit`／`amb`／`end`） |
| `--measured_result <file>` | 官方相容 | 將計時結果寫入指定 JSON 檔 |
| `--measure` | 官方相容 | 啟用計時量測 |
| `--noflush <0\|1>` | 官方相容 | 控制串流輸出是否即時 flush |
| `--version` | 官方相容 | 顯示版本資訊並離開 |
| `-h`, `--help` | 官方相容 | 顯示參數說明並離開 |
| `-j`, `--threads <n>` | **Plus 額外** | 指定執行緒數（預設：全部核心 − 2） |
| `--chunk-kb <kb>` | **Plus 額外** | 指定平行切塊大小（KB，預設 `512`） |

> **小篆（`seal`）顯示提醒**：`t2seal` / `s2seal` 使用 Unicode 18.0 小篆區塊（`U+3D000–U+3FC3F`），需另行安裝支援該區塊的字型（例如開源的 [Sealie](https://github.com/iebb/sealie)）。一般將小篆畫在普通漢字碼位的字型無法正確顯示轉換結果。

---

## 實測速度比較（1 GB 文字檔）

1 GB 純文字檔，**三者轉換後結果比對完全相同**：

| 模式 | 工具 / 版本 | 耗時（秒） | 平均（秒） | 相較官方加速 |
|---|---|---|---:|---:|
| `tw2s` | 官方 `opencc-v1.4.2.dev62`（1T） | 13.71 s / 13.57 s | **13.64 s** | 1.0× |
| `tw2s` | **OpenCC Plus `0.0.5.0`** | 1.74 s / 1.73 s | **1.74 s** | **7.9×** |
| `tw2s` | **EmEditor OpenCC Plugin `0.0.8.2`**（16T） | 1.46 s | **1.46 s** | **9.3×** |
| `tw2sp_jieba` | 官方 `opencc-v1.4.2.dev62`（1T） | 215.97 s / 210.65 s | **213.31 s** | 1.0× |
| `tw2sp_jieba` | **OpenCC Plus `0.0.5.0`** | 4.58 s / 4.55 s | **4.57 s** | **46.7×** |
| `tw2sp_jieba` | **EmEditor OpenCC Plugin `0.0.8.2`**（16T） | 2.39 s | **2.39 s** | **89.3×** |

---

## 準確度驗證（6 MB 寫實語料，26 種官方模式）

- **測試語料**：`realistic_6mb.txt`（6,293,336 bytes）
- **對照基準**：`BYVoid/OpenCC` 官方 `opencc`（1T） vs `opencc-plus-linux`（4T）
- **結果統計**：**22/26 位元組完全一致（`EXACT`）**；其餘 **4 項**（`hk2sp.json` 1 行、`hk2sp_jieba.json` 1 行、`tw2sp.json` 2 行、`tw2sp_jieba.json` 2 行，位於 ~2.000 MB 與 ~5.994 MB）經單行驗證確認 **全數為官方 `opencc` 自身 `1 MB − 16 字` 切塊誤轉**，`opencc-plus` 整檔與單行及官方單行 **100% 一致（26/26 通過）**。

**差異處範例（`hk2sp.json`，Line 11480，約 ~5.994 MB）**：
- **原文**：`...計程車賓士滑鼠與網路軟體...`
- **官方（整檔誤轉）**：`...计程车宾士滑鼠与网路软体...`（`滑鼠` 被切開漏轉）
- **Plus（正確）**：`...计程车宾士鼠标与网路软体...`

---

## 圖示設計意義

`opencc-plus.exe` 圖示採用外方內圓徽章造型，中央以 **書法楷書「字」** 筆觸呼應官方 OpenCC 經典視覺，搭配環形轉換箭頭與 `+` 符號，代表在相容官方 OpenCC 的基礎上，進一步提供多執行緒加速、雙模式介面與邊界修正等加強功能。圖示包含 16 / 24 / 32 / 48 / 64 / 128 px 透明背景多尺寸，縮小時依然清晰辨識。

---

## 授權與分工

- **作者**：skyuns
- **授權**：[Apache-2.0 License](LICENSE)
- **分工說明**：
  - 方案計畫：由 **Muse** 草擬。
  - 邏輯程式碼、圖示、編譯與說明文件：**100% Antigravity 自主生成**。