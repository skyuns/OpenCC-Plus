# OpenCC Plus

基於官方 [BYVoid/OpenCC](https://github.com/BYVoid/OpenCC) 詞庫與設定格式打造的高速多執行緒繁簡轉換工具（單一靜態執行檔 `opencc-plus.exe`，同時支援圖形介面與命令列）。

> 方案計畫由 **Muse** 草擬；主要程式碼、圖示、編譯與說明文件由 **Antigravity** 生成，部分調整由 **Muse** 協助。

---

## 專案定位與核心原則

- **目標**：打造官方 OpenCC（`BYVoid/OpenCC`）的高速、穩定、單一執行檔替代工具 `opencc-plus.exe`。
- **資料與設定全用官方**：不自帶詞庫、不維護詞庫同步；直接讀取官方 portable 結構（`bin/` 往上一層的 `../share/opencc/`）下的 `.json`、`.ocd2` 與 `jieba_dict/`。
- **邏輯對齊官方**：依官方 JSON 的 `normalization`、`segmentation`（`mmseg` / `jieba`）、`conversion_chain`、`group`（`short_circuit` / `union`，含巢狀群組）、`inline`、`may_output_tofu` 語意執行。
- **CLI 與 GUI 分離**：帶參數啟動走純 CLI 模式（**不讀取 `opencc-plus.ini`**）；雙擊無參數啟動則開啟雙分頁圖形介面。

---

## 介面預覽

### 檔案轉換
![檔案轉換介面](docs/screenshot_file_convert.png)

### 文字轉換
![文字轉換介面](docs/screenshot_text_convert.png)

---

## 主要特色

- **直接沿用官方詞庫**：放入官方 OpenCC 的 `bin/` 資料夾即可直接讀取 `../share/opencc/` 的 `.ocd2` 與 `.json` 設定，不需另行維護詞庫。
- **相容 OpenCC 1.1.x 以上（`.ocd2` 格式）**：已實測全部官方 Windows 攜帶版 `1.3.0`～`1.4.2`（0 失敗），並同時支援新版 `jieba_merged.ocd2` 與舊版 `.utf8` 結巴詞典檔（`jieba.dict.utf8` / `hmm_model.utf8` / `user.dict.utf8`）。
- **多核心高速串流**：512 KB 智慧分塊平行處理，速度較官方單執行緒版本提升數倍至十倍以上（依模式與核心數而定）。
- **修正官方分段斷詞問題**：以換行、標點與詞邊界保護切塊，避免官方 1 MB − 16 字切塊造成如「乾坤 → 干坤」之誤轉；全程 Binary I/O 保留原始 LF / CRLF 換行格式。
- **雙模式單一執行檔**：
  - **圖形介面（雙擊開啟）**：
    - **檔案轉換**（淺白背景＋設定內三選一配色，由 Antigravity 創作配色，預設 **C：莫蘭迪藕紫**，可切換 **A：燕麥咖啡**／**B：鼠尾草森林**）：上方顯示目標路徑（過長自動中間 `...` 省略），瀏覽或拖放自動切換左側資料夾清單；左右視窗 **50%／50%** 均分，左側清單右側精簡顯示檔案大小（`B`/`KB`/`MB` 整數、`GB` 一位小數），右側預覽標題顯示編碼、精確位元組數與修改日期；支援 `Ctrl`/`Shift` 多選、自動偵測編碼（含日文常用編碼與無 BOM UTF-16）與重新整理，輸出自動加 `_模式` 後綴不覆蓋原檔（新產生檔案以淡綠底色標示）。
    - **文字轉換**（霧藍＋灰藍）：雙欄純文字轉換（貼上總量上限 **256 MB**、禁貼圖片；超過 `200 KB` 或 `3,000` 行時自動啟用**虛擬捲軸大檔案模式**，以單一外側捲軸瀏覽全文並保留左側編輯、跨頁全選與複製全文，避免 RichEdit 卡頓；即時轉換、差異高亮與候選字皆預設關閉），右側提供中文字型／小篆字型與字級（`預設`/`+2`/`+4`/`+6`）下拉選單（小篆模式自動啟用 DirectWrite 預覽窗，一般模式亦同步套用右欄），左右皆有複製按鈕，原文標題旁顯示字數，底下狀態列顯示位元組大小與耗時；四個進階選項超過 **`200 KB`** 自動變灰停用：
      - **即時轉換**：`200 KB`
      - **顯示差異 (Diff)**：`200 KB`
      - **檢視分詞 (`/`)**：`200 KB`（僅 Jieba 模式開放）
      - **候選字**：`200 KB`（點擊底線高亮字詞可切換一對多候選）
    - **紀錄檔格式（`opencc-plus.log`）**：僅紀錄檔名與耗時（不含引擎欄位與完整路徑），格式為 `[時間] 模式 | 輸入檔名 -> 輸出檔名 (N bytes) | X.XX s | OK/FAIL/CANCEL`，取消勾選「紀錄」即停止寫入；最多保留最新 **100 筆**（超過自動移除最舊紀錄）；若執行檔目錄無寫入權限，會自動改存至 `%APPDATA%\OpenCC-Plus\opencc-plus.log`。
    - **最近 6 次（MRU）快捷列**，一鍵切換常用模式；內建額外 `*` 結巴模式以藍色標示（如 `t2s_jieba`、`tw2s_jieba`、`hk2s_jieba`）；設定與關於視窗皆為模態對話框。
    - 支援 **繁體中文 / 简体中文 / English** 三語介面，圖示與字體隨系統 DPI 縮放。
  - **命令列（帶參數啟動）**：相容官方 `opencc.exe` 常用參數，且 **CLI 模式不讀取 `opencc-plus.ini`**。
- **純讀取偵測官方版本**：介面右下角僅透過 Windows 版本資源 API 讀取同目錄 `opencc.exe` 版本與日期，**不會在背景執行 `opencc.exe`**。
  - 有 `opencc.exe`＋有詞庫：顯示 `詞庫: OpenCC <版本> (<日期>)`，可正常轉換。
  - 無 `opencc.exe`＋有詞庫：顯示 `詞庫: <日期>`，仍可正常轉換。
  - 無詞庫（無論有無 `opencc.exe`）：顯示 `未偵測到 OpenCC 詞庫`，並停用 `開始轉換`／`立即轉換` 按鈕。

---

## 安裝與使用

1. 下載並解壓官方 [OpenCC](https://github.com/BYVoid/OpenCC/releases) Windows 攜帶版（建議 1.4.2 以上）。
2. 將 `opencc-plus.exe` 放進官方 OpenCC 的 `bin/` 資料夾內。
3. **雙擊啟動**：進入圖形介面（`檔案轉換` / `文字轉換`）。
   - **設定檔儲存位置**：預設寫入執行檔同目錄的 `opencc-plus.ini`（方便綠色攜帶）；若所在目錄無寫入權限（例如置於 `C:\Program Files\`），會自動改存至 `%APPDATA%\OpenCC-Plus\opencc-plus.ini`，避免設定因權限不足而靜默遺失。
   - **記憶上次設定**：GUI 會記住上次轉換模式與檔案清單排序方式。
   - **紀錄檔**：`opencc-plus.log` 與 `opencc-plus.ini` 放在同一目錄（同樣遵循上述 `%APPDATA%` 備援），並自動只保留最後 **100 筆**，避免無限增長。
4. **命令列啟動**：例如：
   ```bat
   opencc-plus.exe -c tw2sp_jieba.json -i input.txt -o output.txt
   ```

### CLI 參數說明

與官方 `opencc.exe` 參數相容（且 **CLI 模式不讀取 `opencc-plus.ini`**），並額外提供編碼指定、計時量測、`-t`／`-j`／`--threads` 與 `--chunk-kb`；圖形介面的分詞檢視以 `/` 分隔顯示，而 CLI `--segmentation` 則與官方相同輸出 JSON。

![CLI 執行畫面](docs/screenshot_cli.png)

| 參數 | 來源 | 說明 |
|---|---|---|
| `-c`, `--config <file>` | 官方相容 | 指定設定檔（如 `tw2sp_jieba.json`） |
| `-i`, `--input <file>` | 官方相容 | 輸入檔案路徑（未指定時讀 `stdin`） |
| `-o`, `--output <file>` | 官方相容 | 輸出檔案路徑（未指定時寫 `stdout`） |
| `--path <dir>` | 官方相容 | 額外搜尋設定與詞庫的資料夾 |
| `--in-place` | 官方相容 | 允許 `-i` 與 `-o` 指向同一檔案時安全覆寫（單獨加上而未給 `-o` 仍輸出到 `stdout`、原檔不動） |
| `--include-tofu-risk-dictionaries` | 官方相容 | 啟用擴充字（豆腐字風險字典） |
| `--segmentation` | 官方相容 | 逐行輸出分詞結果 JSON（與 `--inspect`／`--ambiguities` 互斥） |
| `--inspect` | 官方相容 | 逐行輸出各階段轉換詳情 JSON |
| `--ambiguities` | 官方相容 | 輸出多義候選 JSONL（`def`／`lit`／`amb`／`end`） |
| `--measured_result <file>` | 官方相容 | 將計時結果寫入指定 JSON 檔 |
| `--noflush <0\|1>` | 官方相容 | 控制串流輸出是否即時 flush |
| `--resource-zip <file>` | 官方相容（隱藏） | 直接從 ZIP 資源包讀取設定檔與詞典（透過 `miniz`，支援 `STORED` 與 `DEFLATE` 壓縮） |
| `--`, `--ignore_rest` | 官方相容 | 停止解析後續參數並忽略 |
| `--version` | 官方相容 | 顯示版本資訊並離開 |
| `-h`, `--help` | 官方相容 | 顯示參數說明並離開 |
| `--from-encoding`, `--encoding <enc>` | **Plus 額外** | 指定輸入編碼（預設自動偵測） |
| `--to-encoding <enc>` | **Plus 額外** | 指定輸出編碼（預設同輸入編碼） |
| `--measure` | **Plus 額外** | 於 `stderr` 輸出載入／轉換／總耗時 |
| `-t`, `--threads <n>` (或 `-j <n>`) | **Plus 額外** | 指定執行緒數（`0`=自動 或 `1..256`，預設：全部邏輯核心；異常或超界值直接報錯 `exit 1`） |
| `--chunk-kb <kb>` | **Plus 額外** | 指定平行切塊大小（KB，`64..2048`，預設 `512`；異常或超界值直接報錯 `exit 1`，不套預設 `512`） |

> **預設執行緒數設計**：**CLI** 預設使用全部邏輯核心（`hardware_concurrency()`，可透過 `-t <N>` 指定），以追求批次與測速吞吐量最大化；**GUI** 則預設採用 **`AutoMinus2`（核心數 − 2）**，保留 2 條執行緒給介面與系統維持操作流暢（亦可在設定視窗內切換為「單執行緒」或「全部核心」）。

> **小篆（`seal`）顯示提醒**：`t2seal` / `s2seal` 使用 Unicode 18.0 小篆區塊（`U+3D000–U+3FC3F`），需另行安裝支援該區塊的字型（例如開源的 [Sealie](https://github.com/iebb/sealie)）。一般將小篆畫在普通漢字碼位的字型無法正確顯示轉換結果。

#### `--segmentation` 與 `--ambiguities` 實測範例（與官方 `v1.4.2.dev62` 輸出完全一致）

- **`--segmentation`（`tw2sp_jieba.json`）**
  ```bat
  echo 乾坤滑鼠軟體與網路 | opencc-plus.exe -c tw2sp_jieba.json --segmentation
  ```
  ```json
  {"input":"乾坤滑鼠軟體與網路","segments":["乾坤","滑鼠","軟體","與","網路"]}
  ```
- **`--ambiguities`（`s2t.json`）**
  - 詞組 **`里面`**（`STPhrases` 直接命中，無歧義）：
    ```bat
    echo 里面 | opencc-plus.exe -c s2t.json --ambiguities
    ```
    ```json
    {"lit":"裏面\n"}
    {"end":{"output_bytes":7,"ambiguities":0,"sources":0}}
    ```
  - 拆開單字 **`里，面`**（觸發一對多候選標記）：
    ```bat
    echo 里，面 | opencc-plus.exe -c s2t.json --ambiguities
    ```
    ```json
    {"def":"里"}
    {"def":"面"}
    {"amb":{"t":"裏","s":0}}
    {"lit":"，"}
    {"amb":{"t":"面","s":1}}
    {"lit":"\n"}
    {"end":{"output_bytes":10,"ambiguities":2,"sources":2}}
    ```

---

## 實測速度比較（1 GB 文字檔）

1 GB 純文字檔，**三者轉換後結果比對完全相同**：

| 模式 | 工具 / 版本 | 耗時（秒） | 平均（秒） | 相較官方加速 |
|---|---|---|---:|---:|
| `tw2s` | 官方 `opencc-v1.4.2.dev62`（1T） | 13.71 s / 13.57 s | **13.64 s** | 1.0× |
| `tw2s` | **OpenCC Plus `0.0.7.0`**（16T） | 1.46 s / 1.48 s | **1.47 s** | **9.3×** |
| `tw2s` | **EmEditor OpenCC Plugin `0.0.8.2`**（16T） | 1.46 s | **1.46 s** | **9.3×** |
| `tw2sp_jieba` | 官方 `opencc-v1.4.2.dev62`（1T） | 215.97 s / 210.65 s | **213.31 s** | 1.0× |
| `tw2sp_jieba` | **OpenCC Plus `0.0.7.0`**（16T） | 3.09 s / 3.06 s | **3.08 s** | **69.4×** |
| `tw2sp_jieba` | **EmEditor OpenCC Plugin `0.0.8.2`**（16T） | 2.39 s | **2.39 s** | **89.3×** |

---

## 準確度驗證

### 1. 6 MB 寫實語料（26 種官方 OpenCC Json 模式）

- **測試語料**：`realistic_6mb.txt`（6,293,336 bytes）
- **對照基準**：官方 `opencc-v1.4.2.dev67`（`b53112de`，1T） vs `opencc-plus.exe 0.0.7.0`（4T）
- **結果統計**：**22/26 位元組完全一致（`EXACT`）**；其餘 **4 項**（`hk2sp.json` 1 行、`hk2sp_jieba.json` 1 行、`tw2sp.json` 2 行、`tw2sp_jieba.json` 2 行，位於 ~2.000 MB 與 ~5.994 MB）經單行驗證確認 **全數為官方 `opencc` 自身 `1 MB − 16 字` 切塊誤轉**，`opencc-plus` 整檔與單行及官方單行 **100% 一致（26/26 通過）**。

**差異處範例（`hk2sp.json`，Line 11480，約 ~5.994 MB）**：
- **原文**：`...計程車賓士滑鼠與網路軟體...`
- **官方（整檔誤轉）**：`...计程车宾士滑鼠与网路软体...`（`滑鼠` 被切開漏轉）
- **Plus（正確）**：`...计程车宾士鼠标与网路软体...`

### 2. 60+MB 國語辭典語料（214,576 筆）

- **測試語料**：教育部重編國語辭典修訂本、簡編本與成語典合併語料（214,576 筆，原 CSV 60.9 MB／簡體基準檔 63.8 MB UTF-8，簡體基準由官方 `dev67 tw2s` 產生）
- **對照基準**：官方 `opencc-v1.4.2.dev67`（`b53112de`） vs `opencc-plus.exe 0.0.7.0`
- **結果統計**：`t2s`、`tw2s`、`tw2sp`、`tw2sp_jieba`、`s2t`、`s2tw`、`s2twp`、`s2tw_jieba` **8/8 SHA-256 100% 一致**。

---

## 圖示設計意義

`opencc-plus.exe` 圖示採用外方內圓徽章造型，中央以 **書法楷書「字」** 筆觸呼應官方 OpenCC 經典視覺，搭配環形轉換箭頭與 `+` 符號，代表在相容官方 OpenCC 的基礎上，進一步提供多執行緒加速、雙模式介面與邊界修正等加強功能。圖示包含 16 / 24 / 32 / 48 / 64 / 128 px 透明背景多尺寸，縮小時依然清晰辨識。

---

## 相容性與技術來源（Apache-2.0）

### 官方 Windows 攜帶版相容性實測（`1.1.9`～`1.4.2.dev67`）

直接以官方攜帶版 `share/opencc/` 內附之標準 `.json`、`.ocd2` 詞典（含 `STPhrases.ocd2`、`STCharacters.ocd2`、`TSPhrases.ocd2`、`TSCharacters.ocd2`、`TWPhrases.ocd2`、`HKVariants.ocd2` 等）與 `jieba_dict/` 進行載入與轉換測試：

| 官方版本 | JSON 模式數 | 實測結果 | `jieba_dict` 格式 |
|---|---:|---|---|
| `ver.1.1.9` | — | 無官方 Windows 攜帶版（僅原始碼，確認為相同 `.json`／`.ocd2` 格式） | — |
| `ver.1.2.0` | — | 無官方 Windows 攜帶版（僅 `opencc-1.2.0.tar.gz`） | — |
| `ver.1.3.0` | 16 | **16/16 OK**（0 fail） | 5 個 `.utf8` 詞典檔 |
| `ver.1.3.1` | 19 | **19/19 OK**（0 fail） | 5 個 `.utf8` 詞典檔 |
| `ver.1.3.2` | 23 | **23/23 OK**（0 fail） | 5 個 `.utf8` 詞典檔 |
| `ver.1.4.0` | 23 | **23/23 OK**（0 fail） | 5 個 `.utf8` 詞典檔 |
| `ver.1.4.1` | 23 | **23/23 OK**（0 fail） | 5 個 `.utf8` 詞典檔 |
| `ver.1.4.2` | 23 | **23/23 OK**（0 fail） | 5 個 `.utf8` 詞典檔 |
| `v1.4.2.dev67` | 26 | **26/26 通過**（詳見上方準確度驗證） | `jieba_merged.ocd2`（含小篆 `t2seal`/`s2seal`） |

> 註：不支援早期 OpenCC 1.0.x 的 `.ocd`（Darts-Clone）格式。

- **直接引用之官方相依套件**：`BYVoid/OpenCC` repo 內附之 `deps/rapidjson-1.1.0`（JSON 解析）與 `deps/marisa-0.3.1`（Trie 索引）。
- **第三方 ZIP 解壓套件**：[`miniz 3.1.2`](https://github.com/richgel999/miniz)（[MIT License](src/third_party/miniz_LICENSE)），用於 `--resource-zip` 直接讀取壓縮資源包；官方 OpenCC 規定檔案須平放於 ZIP 根目錄且僅接受 `STORED`（不壓縮），OpenCC Plus 不限目錄層級（根目錄或任意子目錄皆可自動匹配）並同時支援 `STORED` 與 `DEFLATE` 壓縮。
- **對齊官方規格與邏輯**：
  - `.ocd2` 二進位字典格式（`OPENCC_MARISA_0.2.5` + `SerializedValues`）讀取方式。
  - `.json` 設定管線（`normalization`、`segmentation`、`conversion_chain`、`group`、`inline`、`may_output_tofu`）語意與群組優先順序。
  - `fast_jieba` 演算法對齊 `BYVoid/OpenCC` 之 `JiebaSegmentation.cpp` + `cppjieba`（權重公式、`SPECIAL_SEPARATORS`、DAG+DP、Viterbi HMM），並相容新版 `jieba_merged.ocd2` 與舊版 `.utf8` 結巴詞典檔。
  - CLI 輸出規格：`--segmentation`、`--inspect`、`--ambiguities`（`def`／`lit`／`amb`／`end` JSONL）與 `--measured_result`。
- **自行重新實作部分**：多執行緒智慧邊界切塊串流引擎、BMP 查找表 `FastDict`（合併緊湊 `BmpEntry` 降低快取未命中、含 SWAR ASCII 與 8 KiB BMP 候選位元圖跳過）、`fast_jieba` 零每句配置與短詞快路徑優化、多編碼自動偵測、Win32 雙模式圖形介面（含 **256 MB 虛擬捲軸大檔案文字轉換引擎**、有界 LCS 差異高亮／候選字互動，以及 DirectWrite 小篆預覽排版）。

---

## 進化過程與比較

| 程式 | 形式 | 詞庫 | 連結 |
|---|---|---|---|
| EmEditor-OpenCC-Macro | EmEditor 巨集（三種邏輯） | 巨集內嵌 | https://github.com/skyuns/EmEditor-OpenCC-Macro |
| EmEditor-OpenCC-Plugin | EmEditor 外掛 DLL | DLL 內嵌 | https://github.com/skyuns/EmEditor-OpenCC-Plugin |
| OpenCC-Plus | 單一 exe，GUI+CLI | 外部官方詞庫 | https://github.com/skyuns/OpenCC-Plus |
| OpenCC-Pro | 單一 exe，GUI+CLI | 內建官方詞庫，外部優先 | https://github.com/skyuns/OpenCC-Pro |

---

## 授權與分工

- **作者**：skyuns
- **授權**：[Apache-2.0 License](LICENSE)（第三方授權：[miniz](src/third_party/miniz_LICENSE)／[cppjieba](src/third_party/cppjieba_LICENSE)／[rapidjson](src/third_party/rapidjson_LICENSE)／[marisa](src/third_party/marisa_LICENSE)）｜未包含詞庫，須配合 BYVoid/OpenCC 詞庫
- **分工說明**：
  - 方案計畫：由 **Muse** 草擬。
  - 主要程式碼、圖示、編譯與說明文件：**Antigravity** 生成（部分調整由 **Muse** 協助）。