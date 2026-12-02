# DSM 音樂模組播放器（SHK3_.EXE，SHA-256 76252b57…）

位址為 Ghidra／Capstone 線性位址（程式基底 0x10000、資料基底 0x50000、0x58000 以上是 BSS），全部以組合語言逐條核對（工具：`tools/asm.py`）。
證據等級：**已證實**＝讀過組合語言（附關鍵指令位址）；**強推論**＝有程式依據，但意義或實際效果沒有逐一驗證；**未知**。
標 **⚠慣例不同** 的地方是本播放器與一般 ProTracker（MOD）／ScreamTracker 3（S3M）做法不同的行為，移植時要照本文，不要照格式說明。

本播放器就是內建 WDRV 驅動框架裡的 DSIK 風格 DSM 播放器；遊戲只用 DSM（`0x3e92d` 依型別分派，0＝DSM 0x3c09a；1–5、0x80–0x83 是其他格式的載入器，遊戲沒用）。
驅動層（命令 0x41586、軟體混音器 0x42220、混音 0x43942）見 re/sound.md §1；本文只補充與音樂相關的部分，並修正 sound.md 的兩處說法（§11.4）。

---

## 0. 函式一覽

| 位址 | 名稱（本文用） | 一句話 | 等級 |
|---|---|---|---|
| 0x1389c | 遊戲：播音樂 | 在資料包 1 找 [0xa2287] 檔名；找不到只設 0x394be(18,200)；找到呼叫 0x17c4c | 已證實 |
| 0x17c4c | 遊戲：載入並播放 | 0x3e92d(型別 0) 載入 → 0x394be(18,200) → 0x395ac 播放 → [0xa1528]=0x50 → 0x14cd1(0x50) → 0x3956e(0xff) | 已證實 |
| 0x17ca9 | 遊戲：停止並釋放 | [0xa14e0]≠0 且 [0xa14f0]≠0 → 0x395fd 停止、0x3c271 釋放、[0xa14f0]=0 | 已證實 |
| 0x14cd1 | 遊戲：設音樂音量 | [0xa2553]＝0 時 → 0x3952c(x)、0x3956e(0xff) | 已證實 |
| 0x3e92d | 依型別載入 | ebx=0 → jmp 0x3c09a | 已證實 |
| 0x3c09a | DSM 載入（從已開啟的檔） | 讀 RIFF/DSMF，逐塊處理 SONG／INST／PATT，其他塊略過 | 已證實 |
| 0x3bf1b | INST 載入 | 讀 0x40 bytes 樣本頭＋資料，交驅動轉換 | 已證實 |
| 0x3c03f | PATT 載入 | 整塊原樣讀進記憶體 | 已證實 |
| 0x3c271 | 釋放模組 | 釋放所有樣本、pattern、表與模組 | 已證實 |
| 0x394dc | 樣本交給驅動 | 0x4143e 轉換資料（差分／±0x80），驅動 loadSample 回傳資料指標存 +0x1c | 已證實 |
| 0x395ac → 0x36d9a | 開始播放 | 設全域狀態、清聲道、設初始聲像、掛 tick 回呼 0x36ec8、設 BPM | 已證實 |
| 0x395fd → 0x36e46 | 停止 | 拆 tick 回呼、清聲道、停聲並聲像回 0x40、[0x5359c]=0 | 已證實 |
| 0x39611 → 0x36e8b | 暫停 | 狀態 2，送 stop 給所有音樂聲道（**沒有呼叫者**） | 已證實 |
| 0x39625 → 0x36eb3 | 繼續 | 狀態 1（**沒有呼叫者**；不會重啟已停的聲音） | 已證實 |
| 0x395c7 | 播放指定 order 範圍 | 暫時改 +0x20/+0x22/+0x24 後呼叫 0x36d9a（**沒有呼叫者**） | 已證實 |
| 0x39639 | 取播放狀態 [0x535a8] | **沒有呼叫者** | 已證實 |
| 0x3952c | 設音樂音量 | [0x535a8]≠0 時 [0x52f94]=x，並對音樂聲道重送音量 | 已證實 |
| 0x36ec8 | **tick 回呼** | 每 tick 一次：倒數 speed；到 0 推進 row，否則跑 tick 效果 | 已證實 |
| 0x37035 | row 解碼（單一事件） | 讀 1 個聲道事件寫進聲道結構；0 byte＝本 row 結束（CF=1） | 已證實 |
| 0x37099 | row 處理（tick 0） | 換樂器、設音量、算週期、觸發音符、跳 tick-0 效果表 0x37159 | 已證實 |
| 0x37138 | tick 處理（tick≠0） | 跳 tick 效果表 0x37199 | 已證實 |
| 0x36ffb | 送出 | 把聲道旗標當驅動命令位元送給 0x41586 | 已證實 |
| 0x36d47 | 音符 → 週期 | 週期＝表[音符]×8363／取樣率，夾在 28..6848 | 已證實 |
| 0x36d7c | 清聲道結構 | 清 0x52f9c 起 [0x5359c]×0x30 bytes | 已證實 |
| 0x3741c | 音量滑動共用 | Axy 與 5xy／6xy 用 | 已證實 |
| 0x3949a → 0x439d4 | 混音 poll | 120 Hz 計時中斷 0x17aef 每次呼叫；在混音途中呼叫 tick 回呼 | 已證實 |
| 0x421eb／0x421f2／0x42215 | 驅動：設 tick 回呼／設 BPM／拆回呼 | 軟體混音器版本（SB／PAS／WSS 共用 vtable 0x5491c） | 已證實 |

---

## 1. 呼叫鏈與時序

```
計時中斷 0x17aef（120 Hz） → 0x3949a（防重入 [0x535b2]）→ [0x54202]＝0x439d4 混音 poll
    0x439d4：依 DMA 位置算出要補的取樣數，分段混音；每段開始若 [0x54d70]≤0 → call [0x54d68]（＝0x36ec8 tick 回呼）
             [0x54d70] += [0x54d6c]（每 tick 取樣數）
```
- **tick 長度不是由 120 Hz 中斷決定，而是由「已混音的取樣數」決定**：每混 [0x54d6c] 個取樣（立體聲以 frame 計）呼叫一次 tick。已證實（0x43a39–0x43a67）。
- 分段長度 ecx＝min(round_up_32(剩餘 tick 取樣), 本次可混)（0x43a4e–0x43a5a）：tick 邊界落在 32 取樣的格點上，誤差帶到下一個 tick（[0x54d70] 可以變負），**平均長度精確、單次抖動 <32 取樣（22050 Hz 下 <1.5 ms）**。已證實。
- 初值 [0x54d70]＝0（驅動初始化 0x41faa）→ 驅動啟動後第一次混音就先呼叫一次回呼；[0x54d6c] 初值 0x100。開始播放時只換回呼與 BPM，不清 [0x54d70]（殘餘值沿用，最多差一個 tick）。已證實。

### 1.1 tick 頻率（BPM）

`0x421f2(dl=bpm)`：`ecx = bpm<<8`；ecx≠0 時 `[0x54d6c] = 混音率×0x280 / (bpm×256)`（整數除法）。已證實（0x421f5–0x4220c）。

```
每 tick 取樣數 = floor(混音率 × 640 / (bpm × 256)) = floor(混音率 × 2.5 / bpm)
混音率 22050（SETUP.CFG +6，使用者設定）→ floor(55125 / bpm)
bpm 125 → 441 取樣 → 50 Hz（20 ms）
```
即一般 MOD 的「tick Hz = bpm×2/5」，但**有整數截斷**，且單位是混音取樣。所有實檔 bpm＝125 且沒有任何 Fxx≥0x20（§2.3），所以實際恆為 441 取樣／tick。

### 1.2 speed（每 row 的 tick 數）

[0x535a4]＝speed，[0x535a5]＝倒數計數器。tick 回呼 0x36ec8：`dec [0x535a5]; jle → row`（有號 byte）。row tick 時 [0x535a5]＝speed（0x36f04–0x36f09）。所以每 row＝speed 個 tick：1 個 row tick（tick 0）＋ speed−1 個效果 tick。已證實。
「目前 tick 序號」在 E9x／ECx／EDx 裡以 `speed − counter` 計算（0x37550、0x3759a、0x375bb）：row tick＝0，之後 1、2、…。已證實。

---

## 2. DSM 檔格式（以程式讀法為準）

### 2.1 RIFF 外框（0x3c09a）

| 項目 | 程式行為 | 等級 |
|---|---|---|
| 檔頭 12 bytes | `'RIFF'`、長度 L、`'DSMF'`；不符 → 錯誤碼 1（[0x12bca8]） | 已證實（0x3c0f3–0x3c103） |
| 長度檢查 | L+8 ≤ 呼叫端給的檔案大小（edx），否則錯誤 | 已證實（0x3c113–0x3c120） |
| 塊迴圈 | 剩餘＝L−4；每塊讀 8 bytes（id、長度 n），剩餘 −= n+8；**剩餘＝0 才結束**（不是 ≤0） | 已證實（0x3c12f–0x3c16b） |
| 對齊 | **不做 RIFF 偶數補齊**。實檔 PATT 長度多為奇數（793、441…）且沒有補齊位元組，與程式一致 | 已證實（程式＋39 檔逐塊走完 RIFF 長度剛好相符） |
| `SONG` | 讀 n bytes 到模組結構（配置 0xc8 bytes、清 0，0x3c0a7）；再配置樣本指標表 nsmp×4 存 +0xc0、pattern 指標表 npat×4 存 +0xc4 | 已證實（0x3c177–0x3c1bb） |
| `INST` | 第 i 個 INST（檔案出現順序）→ Samples[i]；個數超過 SONG.nsmp → 錯誤 1 | 已證實（0x3c1cf–0x3c207） |
| `PATT` | 第 j 個 PATT → Patterns[j]；超過 SONG.npat → 錯誤 1 | 已證實（0x3c214–0x3c24c） |
| 其他 id | lseek 跳過 n bytes | 已證實（0x3c24e–0x3c25f） |
| 順序 | SONG 必須在 INST／PATT 之前（否則 nsmp／npat 是 0 → 錯誤）。實檔順序：SONG、PATT×npat、INST×nsmp | 已證實 |

### 2.2 SONG 塊（0xc0 bytes；記憶體模組結構前 0xc0 bytes 就是它）

| 位移 | 型別 | 意義 | 程式是否讀 | 等級 |
|---|---|---|---|---|
| +0x00 | char[28] | 曲名 | 不讀 | 已證實（無存取） |
| +0x1c | word | 版本 | 不讀 | 已證實 |
| +0x1e | word | 旗標 | 不讀 | 已證實 |
| +0x20 | word | 起始 order 位置 → [0x5359e]（只取低位元組） | 讀（0x36db8） | 已證實 |
| +0x22 | word | 重播位置（restart）→ [0x535a0] | 讀（0x36dc1） | 已證實 |
| +0x24 | word | order 數 → [0x5359f] | 讀（0x36dca） | 已證實 |
| +0x26 | word | 樣本數 | 載入、row 處理讀 | 已證實 |
| +0x28 | word | pattern 數 | 載入、換 pattern 時讀 | 已證實 |
| +0x2a | word | 聲道數 → **[0x5359c]** | 讀（0x36daf） | 已證實 |
| +0x2c | byte | global volume | **不讀** | 已證實（模組指標只有 0x36d9a、0x36efe、0x370a0 三處取用，皆無 +0x2c） |
| +0x2d | byte | master volume | **不讀** | 已證實（同上） |
| +0x2e | byte | 初始 speed → [0x535a4] | 讀（0x36dd3） | 已證實 |
| +0x2f | byte | 初始 BPM → [0x535a6]，播放時設 tick 頻率 | 讀（0x36ddb、0x36e31） | 已證實 |
| +0x30 | byte[16] | 每聲道初始聲像（0x00 左、0x40 中、0x80 右）；只讀前 nch 個 | 讀（0x36e0e） | 已證實 |
| +0x40 | byte[128] | order 表（pattern 編號）；只用前 norders 個 | 讀（0x36f6f） | 已證實 |
| +0xc0 | dword | （執行期）樣本指標表 | | 已證實 |
| +0xc4 | dword | （執行期）pattern 指標表 | | 已證實 |

### 2.3 INST 塊（0x40 bytes 頭＋資料；頭直接讀進 0x40 bytes 樣本結構）

| 位移 | 型別 | 意義 | 等級 |
|---|---|---|---|
| +0x00 | char[13] | 檔名（實檔皆空）；不讀 | 已證實（無存取） |
| +0x0d | byte | 旗標：bit0＝循環；bit1＝**有號**（不做 ±0x80）；bit6（0x40）＝差分編碼，載入時累加還原；bit7＝沒有資料（不讀資料、指標設 0） | 已證實（0x3bf6c、0x3bff6、0x41447–0x414d1） |
| +0x0e | byte | 隨旗標一起以 word 傳給 0x4143e，但沒被使用 | 已證實 |
| +0x0f | byte | 樣本預設音量（0–64） | 已證實（0x370d3） |
| +0x10 | dword | 長度（bytes）；0 → 不讀資料、指標設 0 | 已證實（0x3bf66） |
| +0x14 | dword | 循環起點（相對）；**bit0＝0 時載入後改成長度** | 已證實（0x3bff6–0x3c002） |
| +0x18 | dword | 循環終點（相對）；bit0＝0 時改成長度 | 已證實 |
| +0x1c | dword | 檔案裡是殘留指標；載入後改為資料指標 | 已證實（0x3bf8a、0x39500） |
| +0x20 | word | C4 取樣率（音符 49 以此速率播放） | 已證實（0x370c3、0x36d53） |
| +0x22 | word | 不讀（實檔 0） | 已證實 |
| +0x24 | char[28] | 樣本名（實檔如 "cd-heavy-snare"）；不讀 | 已證實（無存取） |

- 資料緊接在頭後，長度＝+0x10；**程式不依 INST 塊長度定位**（照 +0x10 讀，塊長不符會錯位；實檔 39 檔全部「塊長＝0x40＋長度」）。
- 樣本交給驅動（0x394dc）：0x4143e 依旗標：`flags&0x40` → 差分還原（逐 byte 累加）；`!(flags&2)` → 每 byte XOR 0x80。SB／PAS／WSS 的 loadSample（0x421e4）只回傳原指標（不複製）。已證實。
- 實檔：所有非空樣本旗標＝2（有號、不循環）或 3（有號、循環），沒有差分、沒有無號；取樣率全部 8363；空樣本（長度 0）旗標 0、取樣率 0，且沒有任何音符用到空樣本。

### 2.4 PATT 塊

```
word  長度（＝塊長，含這 2 bytes）    ← 播放器略過，從 +2 開始讀
事件序列，直到 64 個 row 結束；每個 row 以 0x00 結尾
```
**事件（0x37035，已證實 0x37035–0x37098）**：
```
b = 讀 1 byte
b == 0     → 本 row 結束
ch = b & 0x0f                       （最多 16 聲道；聲道結構＝[0x535b6 + 4ch]）
b & 0x80 → 音符 1 byte：≤0x60 才寫入 聲道.note；**旗標仍設「有音符」**
b & 0x40 → 樂器 1 byte：≠0 才寫入 聲道.inst；旗標仍設「有樂器」
b & 0x20 → 音量 1 byte：≤0x40 才寫入 聲道.vol；旗標仍設「有音量」
b & 0x10 → 效果 2 bytes（效果號、參數）：效果號 ≤0x0f 才寫入（不設旗標）
聲道.flags |= (音符?2:0) | (樂器?1:0) | (音量?8:0)
```
- 每個 pattern 固定 64 row：播放器用常數 0x40 判斷（0x36f37），**不看 pattern 長度欄**。已證實。
- 實檔：音量欄（0x20）**完全沒用到**；音量都用 Cxx。音符值 25–87。

### 2.5 實檔驗證

cd1 的 39 個 DSM（cd2 同名檔內容相同），以本文讀法逐塊、逐事件解析（腳本在 scratchpad，未存入專案）：

| 欄位 | 全部 39 檔 |
|---|---|
| 版本／旗標 | 0／0 |
| 起始 order／restart | 0／0（→ 全部無限循環，§4.3） |
| nsmp | 31（非空 2–16 個） |
| nch | 8 |
| global／master volume | 64／96（程式不讀） |
| 初始 speed／BPM | 6／125 |
| 聲像 chnmap 前 8 | 0, 0x80, 0x80, 0, 0, 0x80, 0x80, 0（左右右左左右右左） |
| 每 pattern row 數 | 全部 64；pattern 長度欄＝塊長 |
| 每首第一個 pattern 的 row 0 | 都有 Fxx 設 speed（2–11 不等） |

**FIGHT01.DSM**（117002 bytes，RIFF 長度 116994）：曲名 "Untitled song"；orders 12＝[0,1,2,3,4,5,6,1,2,3,4,5]；pattern 7；樣本 31（非空 14：#1–#14，其中 #6、#7、#9、#10 循環，#9–#11 音量 40、#14 音量 58，其餘 64）；8 聲道；第一 row：ch0 音符 71 樂器 2 效果 8 參數 0x3c、ch2 F05……。整首一輪 3840 tick＝76.80 秒（speed 會變，依實檔模擬）。

**效果使用統計（不重複的檔）**：1xx 62 次、2xx 6、3xx 245、8xx 1181、Cxx 8960、D00 6、Fxx 62（參數 2–16，全部 <0x20）。**沒有** 0xy、4、5、6、7、9、A、B、Exy。移植時優先保證 1、2、3、8、C、D、F 正確。

---

## 3. 記憶體結構

### 3.1 聲道結構（0x52f9c＋ch×0x30，32 個；指標表 [0x535b6＋4ch]）

| 位移 | 型別 | 意義 | 等級 |
|---|---|---|---|
| +0x00 | byte | 最後的音符（1–96） | 已證實 |
| +0x01 | byte | 最後的樂器（1 起算） | 已證實 |
| +0x02 | byte | 基準音量（0–64） | 已證實 |
| +0x03 | byte | 聲像（送驅動的 dh） | 已證實 |
| +0x04 | word | 本 row 效果：低位元組＝效果號、高位元組＝參數；每 row 開始清 0 | 已證實（0x36fb0） |
| +0x06 | word | 目前 C4 取樣率（換樂器時從樣本 +0x20 抄；E5x 會改） | 已證實 |
| +0x08 | byte | 觸發音符時＝音量，之後每個非 row tick −1（到 0 停）；**沒有任何地方讀它**（殘留） | 已證實 |
| +0x09 | byte | 旗標＝**本 tick 要送的驅動命令位元**：1 設樣本（從頭播）、2 設週期、4 停止、8 音量、0x10 聲像、0x20 取樣偏移；row 開始時 `&= 0x80` | 已證實（0x36fad、0x36ffb） |
| +0x0a | byte | 3xx 記憶 | 已證實 |
| +0x0b | byte | 輸出音量（0–64，顫音量後的值） | 已證實 |
| +0x0c | dword | 輸出週期（送驅動的 ecx） | 已證實 |
| +0x10 | dword | 樣本結構指標 | 已證實 |
| +0x14 | dword | 基準週期（滑音作用在它） | 已證實 |
| +0x18 | dword | 3xx 目標週期 | 已證實 |
| +0x1c | dword | 9xx 取樣偏移（bytes） | 已證實 |
| +0x20 | byte | 4xy 位置 | 已證實 |
| +0x21 | byte | 4xy 記憶（兩個 nibble 各自記） | 已證實 |
| +0x22 | byte | 7xy 位置 | 已證實 |
| +0x23 | byte | 7xy 記憶 | 已證實 |
| +0x24／+0x28／+0x2c | dword×3 | 0xy 三個週期（輪替） | 已證實 |

旗標 0x80：0x36ffb 看到 0x80 時保留 0x80、不送命令；但**全程式沒有任何地方設它**（播放開始清 0），實際無作用。已證實（全碼搜尋 `[x+9]` 寫入）。

### 3.2 全域變數

| 位址 | 意義 | 初值（0x36d9a） | 等級 |
|---|---|---|---|
| [0x5359c] | 音樂聲道數（SONG +0x2a）；停止時歸 0 | nch（實檔 8） | 已證實 |
| [0x5359e] | 目前 order 位置 | SONG +0x20 | 已證實 |
| [0x5359f] | order 數 | SONG +0x24 | 已證實 |
| [0x535a0] | restart 位置 | SONG +0x22 | 已證實 |
| [0x535a1] | 目前 pattern 號（只寫不讀） | 0 | 已證實 |
| [0x535a2] | 目前 row | 0 | 已證實 |
| [0x535a3] | 下一個 row tick 的跳轉模式：0 正常、1 pattern break、2 指定 order（開始播放與 Bxx） | **2** | 已證實 |
| [0x535a4] | speed | SONG +0x2e | 已證實 |
| [0x535a5] | tick 倒數 | 0 | 已證實 |
| [0x535a6] | BPM | SONG +0x2f | 已證實 |
| [0x535a7] | Bxx 參數 ≥0x80 時存 參數&0x7f；**沒有任何地方讀** | 0 | 已證實 |
| [0x535a8] | 狀態：0 停止、1 播放、2 暫停 | 1 | 已證實 |
| [0x535aa] | 目前 row 讀取指標 | | 已證實 |
| [0x535ae] | 模組指標 | | 已證實 |
| [0x52f94] | 音樂音量（×/256） | 驅動初始化 0x100（0x39453） | 已證實 |

---

## 4. tick 回呼 0x36ec8（已證實 0x36ec8–0x36ff3）

```
if 狀態 == 2: return                          // 暫停：連 tick 都不數
if --counter > 0:                              // 非 row tick
    for ch in 0..nch-1: tickEffects(ch); commit(ch)
    return
// row tick
counter = speed
mode = jumpMode; jumpMode = 0
switch mode:
  0: row++; if row < 64: goto PROCESS_ROW      // 指標接著讀
     row = 0; goto NEXT_ORDER
  1: goto NEXT_ORDER                            // pattern break（row 已由 Dxx 設好）
  2: goto LOAD_ORDER                            // 開始播放／Bxx（order、row 已設好）
  3+: （不可達：沒有任何地方寫 3 以上）
NEXT_ORDER: order++
LOAD_ORDER:
  if order >= norders:
      if restart >= norders: stop(); return     // 0x36ff4 → 0x36e46
      order = restart
  pat = orders[order]
  if pat >= npat: goto NEXT_ORDER               // 無效 pattern 號直接跳過
  p = Patterns[pat] + 2
  repeat row 次: 解碼一整個 row（0x37035，**會寫入聲道結構**）   // ⚠ 見 §4.2
  rowPtr = p
PROCESS_ROW:
  for ch in 0..nch-1: flags &= 0x80; effect = 0
  解碼一整個 row（0x37035），rowPtr 前進
  for ch in 0..nch-1: rowProcess(ch); commit(ch)
```

### 4.1 處理順序
聲道 0 → nch−1，每個聲道「處理完立刻送出」。效果之間的先後（例如 Bxx 與 Dxx 在不同聲道）依聲道編號決定。已證實。

### 4.2 ⚠ pattern break 跳 row 時，被跳過的 row 會寫入聲道記憶
LOAD_ORDER 跳過前 row 個 row 用的是同一個解碼函式 0x37035，它會把被跳過 row 的音符、樂器、音量（≤上限者）寫進聲道 +0/+1/+2（旗標與效果之後在 PROCESS_ROW 被清掉）。影響：之後沒寫樂器的事件、3xx 目標（用 +0 音符）、音量滑動的起點，會用到被跳過 row 的值。已證實（0x36f8a–0x36f9a）。
另外 Dxx 的 row 沒有上限檢查，row≥64 會讀過 pattern 結尾。實檔只有 D00，不會觸發。

### 4.3 循環與結束
- 到 order 表尾：order＝restart；restart ≥ norders 才停止。實檔 restart＝0 → **全部從頭無限循環**。已證實。
- 循環時**不重設 speed／BPM／聲道狀態／聲像**（只有開始播放 0x36d9a 會設）。實檔每首第一 row 都有 Fxx，所以 speed 實際會回到開頭值；但 8xx 改過的聲像會沿用到下一輪（chnmap 只在開始播放時套用）。已證實（程式）；實檔影響為強推論（未逐首比對每輪第一個 8xx 是否都有）。

---

## 5. row 處理 0x37099（tick 0，每聲道；已證實 0x37099–0x37131）

```
al = flags（解碼後的原值）
if al & 1 (有樂器):
    i = inst - 1
    if 0 <= i < nsmp and Samples[i] != 0:
        sample = Samples[i]; rate = sample.rate(+0x20)
        flags &= ~1                     // 只換樂器不重新觸發
        if !(al & 8): vol = outVol = sample.vol(+0x0f); flags |= 8
    // 無效樂器：什麼都不改，旗標 bit0 留著 → 送「設樣本」＝用舊樣本從頭播（⚠ 邊界，實檔不會發生）
if al & 8: outVol = vol
if effect != 4: outPeriod = basePeriod; flags |= 2     // 每個 row 都重送週期，抹掉上一 row 的顫音偏移
if effect != 3 and (al & 2):                            // 有音符且不是 3xx
    basePeriod = outPeriod = noteToPeriod(note, rate)
    vibPos = 0; tremPos = 0; [+8] = vol
    flags |= 1                                           // 從頭播
if effect word != 0: tick0Table[effect]()               // 0x37159
```
重點：
- 樂器號 0（事件有樂器位元但值 0）→ +1 沒更新 → 等於「重用上一個樂器」（重設音量為樣本音量）。
- 換樂器但沒有音符：換 sample 指標與取樣率、音量重設，但不重新觸發，**週期也不重算**（下一個音符才用新取樣率）。
- 有音符但沒樂器：用目前 sample 從頭播（實檔 245 次，全部是 3xx 列）。

### 5.1 送出 0x36ffb（已證實 0x36ffb–0x37034）
```
f = flags; flags = 0
if f == 0: return
if f & 8: dl = (outVol × [0x52f94]) >> 8   (取 bits 8–15)
dh = pan; ecx = outPeriod; edi = sampleOffset; esi = sample
驅動命令(al=f, bl=ch)   // 0x41586 → 0x42220：依位元順序 1→2→4→8→0x10→0x20
```

---

## 6. 音符 → 週期 → 頻率

### 6.1 0x36d47（已證實 0x36d47–0x36d7b）
```
p = PeriodTable[note]                      // dword 表 0x53636，索引 0–96
if rate != 0:
    p = floor(p × 8363 / rate)             // 0x20ab；32 位元乘法後無號除法
    p = clamp(p, 28, 6848)                 // 0x1c..0x1ac0
// rate == 0：不縮放也不夾（空樣本才會）
```
PeriodTable（0x53636；索引 0＝0）：

| 音符 | 週期 |
|---|---|
| 1–12 | 6848 6464 6096 5760 5424 5120 4832 4560 4304 4064 3840 3624 |
| 13–24 | 3424 3232 3048 2880 2712 2560 2416 2280 2152 2032 1920 1812 |
| 25–36 | 1712 1616 1524 1440 1356 1280 1208 1140 1076 1016 960 906 |
| 37–48 | 856 808 762 720 678 640 604 570 538 508 480 453 |
| 49–60 | 428 404 381 360 339 320 302 285 269 254 240 226 |
| 61–72 | 214 202 190 180 170 160 151 143 135 127 120 113 |
| 73–84 | 107 101 95 90 85 80 75 71 67 63 60 56 |
| 85–96 | 53 50 47 45 42 40 37 35 33 31 30 28 |

音符 n：八度 (n−1)/12、半音 (n−1)%12（C 起算）。音符 49 → 428 → 以 C4 取樣率播放（3579364/428＝8363.0 Hz）。索引 97 以上是表外資料（0xy 的音符＋偏移可能讀到，實檔不會）。

### 6.2 週期 → 混音步進（驅動 0x42220 位元 2，已證實）
```
STEPBASE = floor(0x369de4 × 65536 / 混音率)     // 0x41f86–0x41f9d；22050 Hz → 10638421
step(16.16) = floor(STEPBASE / period)            // period=0 時不改
實際頻率 ≈ 3579364 / period  Hz
```
混音沒有內插（取整數位置的 byte，0x43000 系列：`mov bl,[esi]; adc esi,ebp`）。

---

## 7. 效果命令（逐條）

tick-0 表 0x37159、tick 表 0x37199；E 子命令 tick-0 表 0x371d9、tick 表 0x37219。「—」＝該 tick 不做事（跳到 0x37259 `ret`）。效果字為 0 時兩張表都不跑。
x＝參數高 nibble、y＝低 nibble、xx＝整個參數。**除註明外沒有記憶參數**。

| 號 | 意義 | tick 0 | tick ≠ 0 | 記憶／邊界 | 與 MOD／S3M 的差異 | 等級 |
|---|---|---|---|---|---|---|
| 0xy | 琶音 | 0x3725a：用目前音符（+0）與目前取樣率算三個週期 A＝n、B＝n+x、C＝n+y 存 +0x24/+0x28/+0x2c | 0x37285：輪替，輸出 B、C、A、B、C…（tick1＝n+x、tick2＝n+y、tick3＝n） | 三個週期各自經 0x36d47 夾值；n+x/n+y 超過 96 讀表外 | 從音符重算，**不看被 1xx/2xx/3xx 改過的基準週期**；tick 0 用 row 處理時的週期 | 已證實 |
| 1xx | 滑高（週期 −xx） | — | 0x37299：base −= xx，夾 ≥28；輸出＝base | 無記憶 | 與 MOD 同（tick 0 不動） | 已證實 |
| 2xx | 滑低（週期 +xx） | — | 0x372b6：base += xx，夾 ≤6848 | 無記憶 | 同上 | 已證實 |
| 3xx | 滑到音符 | 0x372d5：xx=0 用記憶 +0x0a；存記憶；效果字的參數換成實際值；**目標＝noteToPeriod(+0 音符, 目前取樣率)**；清旗標 bit0（不重新觸發） | 0x372f2：base 朝目標走 xx，到了就停在目標（有號比較） | 記憶 +0x0a；有音符時 row 處理不改週期（`effect==3` 例外） | 沒寫音符的 3xx 也會以「最後音符」重設目標；有樂器時音量會重設為樣本音量 | 已證實 |
| 4xy | 顫音 | 0x3731e：x、y 為 0 的 nibble 各自用記憶 +0x21；寫回記憶與效果字 | 0x3733e：見下方公式 | 記憶 +0x21（分 nibble） | tick 0 不重設輸出週期（row 處理在 effect≠4 才重設） | 已證實 |
| 5xy | 3xx 延續＋音量滑 | 0x37389：只清 bit0 | 0x3738e：先音量滑（xy），再以記憶 +0x0a 做滑到音符 | ⚠ tick 0 **不設目標**；若本 row 有音符，row 處理會直接把週期設到新音符（因為 effect≠3），之後再滑向**舊目標** | ⚠ 與 MOD 不同（MOD 是滑向新音符）；實檔沒用 | 已證實 |
| 6xy | 顫音延續＋音量滑 | — | 0x3739b：先音量滑，再以記憶 +0x21 做顫音 | | 與 MOD 大致同；實檔沒用 | 已證實 |
| 7xy | 音量顫動 | 0x373a5：同 4xy 的記憶規則，記憶 +0x23 | 0x373c5：見下方公式；只改輸出音量 +0x0b | 夾 0..64 | 與 MOD 同；實檔沒用 | 已證實 |
| 8xx | 設聲像 | 0x37404：pan＝xx；送聲像 | — | 無夾值；>0x80 走環繞混音（§9.2） | 值域 0x00–0x80（不是 S3M 的 0–F，也不是 MOD 的 0–FF 線性）；實檔 0–0x7c | 已證實 |
| 9xx | 取樣偏移 | 0x3740c：xx≠0 時偏移＝xx×256；**無論 xx 都送 0x20 命令** | — | 記憶（xx=0 用上次）；不檢查長度 | ⚠ 沒有音符也會把正在播的樣本跳到偏移處；偏移 ≥ 結尾時由混音器的循環規則處理（不循環就停） | 已證實 |
| Axy | 音量滑 | — | 0x3741c：x≠0 → vol += x（夾 64）；否則 vol −= y（夾 0）；輸出音量同步 | 無記憶 | x、y 都非 0 時取 x（與 MOD 同） | 已證實 |
| Bxx | 跳到 order | 0x37442：xx<0x80 → order＝xx、row＝0、模式 2；xx≥0x80 → [0x535a7]＝xx&0x7f（無人讀） | — | 不檢查範圍（≥norders 時由 LOAD_ORDER 轉 restart） | ⚠ 與 Dxx 同 row 時依聲道順序：D 在後 → 模式 1 → 到 **B+1** 的第 D row；B 在後 → B 的 row 0 | 已證實 |
| Cxx | 設音量 | 0x37465：夾 64；vol＝輸出音量＝xx | — | | 同 | 已證實 |
| Dxx | pattern break | 0x37477：row＝x×10＋y（aad，y 可 >9）；模式 1 | — | 不夾 row（§4.2） | 同 row 多個 D：最後一個聲道勝 | 已證實 |
| Exy | 擴充 | 見下表 | 見下表 | | | 已證實 |
| Fxx | speed／BPM | 0x374b3：xx=0 不做事；xx<0x20 → speed＝counter＝xx；xx≥0x20 → BPM＝xx 並立刻改 tick 長度（0x4157a） | — | | 與 MOD 同 | 已證實 |

**Exy 子命令**（x＝子命令、y＝參數）：

| 子 | 意義 | tick 0 | tick ≠ 0 | 等級 |
|---|---|---|---|---|
| E0 | （濾波） | — | — | 已證實（沒實作） |
| E1y | 微滑高 | 0x374db：base −= y，夾 ≥28 | — | 已證實 |
| E2y | 微滑低 | 0x374f8：base += y，夾 ≤6848 | — | 已證實 |
| E3、E4、E6、E7 | 滑音階、顫音波形、**pattern loop**、顫動波形 | — | — | 已證實（**全部沒實作**） |
| E5y | 微調 | 0x37517：rate＝floor(rate × FT[y] / 8363)（**累乘在目前取樣率上**）；以 +0 音符重算週期並送出 | — | 已證實 |
| E8y | 聲像 | 0x37545：pan＝y×8（0..0x78） | — | 已證實 |
| E9y | 重新觸發 | 0x37564：**tick 0 一律重新觸發**（週期＝base、旗標 \|=3） | 0x37550：tick 序號＝y 時再觸發一次 | ⚠ 只在 tick 0 與 tick y 各一次，**不是每 y tick**；已證實 |
| EAy | 微音量升 | 0x3756f：vol += y（夾 64） | — | 已證實 |
| EBy | 微音量降 | 0x37586：vol −= y（夾 0） | — | 已證實 |
| ECy | 切音 | 0x3759a：tick 序號＝y 時 vol＝0（y=0 → tick 0 就切） | 同左 | 已證實（音量歸 0，樣本繼續跑） |
| EDy | 延遲音符 | 0x375bb：tick 序號＝y → 週期＝base、旗標 \|=3（觸發）；否則旗標 &= ~3 | 同左 | ⚠ 音量（Cxx／樂器音量）**在 tick 0 就生效**，只有觸發與週期延後；y≥speed 就永遠不觸發；已證實 |
| EE | **pattern delay** | — | — | 已證實（沒實作） |
| EF | | — | — | 已證實 |

E5 微調表 FT（0x537ba，word×16）：8363 8424 8485 8546 8608 8670 8733 8797 7894 7951 8008 8066 8125 8184 8243 8303（y＝0–7 正、8–15 負）。

**顫音／顫動公式**（正弦表 0x537da，32 bytes：0 25 50 74 98 120 142 162 180 197 212 225 236 244 250 254 255 254 250 244 236 225 212 197 180 162 142 120 98 74 50 25）：
```
// 4xy（0x3733e）                      // 7xy（0x373c5）
old = vibPos; vibPos += x*4 (byte)     old = tremPos; tremPos += x*4
d = (Sine[(old>>2)&31] * y) >> 7       d = (Sine[(old>>2)&31] * y) >> 6
if old >= 0x80: d = -d                 if old >= 0x80: d = -d
outPeriod = clamp(base + d, 28, 6848)  outVol = clamp(vol + d, 0, 64)
```
位置在觸發新音符時歸 0（3xx 例外）。與 PT 的正弦顫音同幅度、同週期（64 步）。已證實。

---

## 8. 音量

### 8.1 每個音樂聲道
```
基準 vol (+2)：樣本音量（換樂器時）／音量欄／Cxx／Axy／EAy／EBy／ECy
輸出 outVol (+0xb)：= vol，7xy 時另算
送驅動 dl = (outVol × M) >> 8  的 bits 0–7     // M＝[0x52f94]，0x3700f–0x3701a
驅動存 列 = dl >> 1（0–32）                       // 0x4229a
```
- SONG 的 global／master volume **完全不參與**（§2.2）。已證實。
- 只有旗標 8 時才重送音量；但 0x3952c 改 M 時會對 0..nch−1 全部重送（以各聲道 +0xb）。已證實（0x3954b–0x3956a）。
- M 的取值（遊戲端，已證實）：每次開始播放後 0x50；主迴圈每圈 室外 0x50／室內 0x28（0x10bba–0x10bea）；過場開始 0x28；劇情直譯器內三處設 0（0x13344、0x13384、0x13419；0x13419 是客棧住宿，見 sound.md §3.4），0x13369 恢復為 [0xa1528]；fight09.dsm 畫面與 gameover.dsm 0xc8（0x147bd、0x14a2c）；兩處淡出迴圈從 0xc8 每 6 tick（120 Hz，50 ms）−10 到 <0（0x149b9、0x14b02）。0x3952c 在 [0x535a8]＝0（沒在播）時**連 M 都不改**（0x39536）。
- 例：outVol 64、M 0x50 → dl＝0x14 → 列 10／32；M 0x28 → 列 5；M 0xc8 → 列 25；M 0x100 → 列 32。

### 8.2 [0xa14f8]
0x14cd1 先寫 `[[0xa14f8]] = x` 再讀回當參數，但 [0xa14f8]（BSS）全程式沒有寫入點（重定位搜尋），0x39641（回傳 0x52f94）也沒有呼叫者。實際送給 0x3952c 的仍是 x（讀回剛寫入的值），不影響音量結果。指標實際值：**未知**（若為 0 則每次寫到線性位址 0）。

---

## 9. 聲像與混音（使用者設定：SB Pro、8 位元立體聲、22050 Hz）

### 9.1 聲像來源
- 開始播放：聲道 ch 的聲像＝SONG +0x30+ch，送命令 0x14（停止＋聲像）（0x36e0c–0x36e25）。停止時全部回 0x40（0x36e62）。
- 8xx（0..0xff 原值）、E8y（y×8）。已證實。

### 9.2 立體聲 8 位元混音（0x437ec 依聲像分派，已證實）
混音緩衝每聲道（左、右）是 16 位元和；每個 voice 的貢獻＝`VolTab[列][s]`，`VolTab[r][s] = (s × r) >> 5`（s＝有號 8 位元樣本，算術右移；0x42148–0x42167）。

| 聲像 p | 分派 | 左 | 右 |
|---|---|---|---|
| 0x00 | 0x425ec | 列 V | 0 |
| 0x01–0x3f | 0x4335c | V | floor(V × p / 64) |
| 0x40 | 0x42c4c | V | V |
| 0x41–0x7f | 0x4335c | floor(V × (128−p) / 64) | V |
| 0x80 | 0x4291c | 0 | V |
| **0x81–0xff** | **0x42fbc** | **+V** | **−V（反相）** |

（0x4335c 的列＝`V*256 ± ...` 後低位元組被樣本覆蓋，等於取 floor；0x433a5–0x433cb。）
注意置中時左右都是全音量（不是 −3 dB）。

### 9.3 混入的聲道數與輸出（0x394be(n, amp) → 0x42113）
- **n＝混音器實際混的聲道數**：0x43942 對 ebx＝0..[0x54d49]−1 逐聲道混（0x439bc–0x439c3），n 夾在 1..32。遊戲開始音樂時（找不到檔也一樣）設 (18, 200) → 混 0–17 號；影片設 (4, 255) → 只混 0–3 號。已證實。
- 8 位元輸出：每個左右和 S 查剪裁表 [0x54d80][S＋0x1000]（0x43815–0x438d5）。表（0x4216c–0x421b0）：
  ```
  h = floor(0x8000 / amp)            // amp=200 → 163
  out8 = 0                            if S < -h
       = ((S + h) × amp) >> 8         if -h ≤ S < h      // S=0 → 127
       = 255                          if S ≥ h
  ```
  amp 夾 ≥8。≈ `out = 127.3 + S × amp/256`，|S|≥163 就削頂。已證實。
- 16 位元輸出（使用者設定不走）：表＝`s × (列×8) / n`（idiv），直接輸出 16 位元和；n 同時是除數。已證實（0x421b3–0x421e0），本設定不適用。
- 第 0 號聲道若已停，負責把緩衝清 0（0x4392d／0x43911 在 ebx＝0 時清）；等同「和從 0 開始」。

### 9.4 樣本播放與循環（驅動，見 sound.md §1.2）
命令 1：位置＝起點、結尾＝起點＋[+0x18]、循環點＝起點＋[+0x14]（不重設 16.16 小數部分）。位置 ≥ 結尾：位置＝位置−結尾＋循環點；仍 ≥ 結尾就停止。DSM 不循環樣本載入時 [+0x14]=[+0x18]=長度 → 播完即停；循環樣本在 [起點, 終點) 循環。已證實。

---

## 10. 對外 API 與遊戲呼叫點

| API | 行為 | 遊戲呼叫點 | 等級 |
|---|---|---|---|
| 0x3e92d(eax=檔案代號, edx=檔案大小, ebx=0) | 載入 DSM（從目前檔案位置） | 0x17c66（eax=[0x12bb98]、edx=[0x12bb90][idx]，idx 由 0x22ffc 在資料包 1 找檔名回傳） | 已證實呼叫；代號／大小表的意義為強推論 |
| 0x395ac(模組) | 已在播（[0x535a8]≠0）就失敗不動；否則開始（§3.2 初值、清聲道、設聲像、掛回呼、設 BPM、狀態 1） | 0x17c84、0x1f19b（[0xa14e0]≠0 時重播目前模組；若還在播則無效。情境未查） | 已證實 |
| 0x395fd | 停止（0x36e46） | 0x17cc5 | 已證實 |
| 0x3c271(模組) | 釋放 | 0x17ccf | 已證實 |
| 0x3952c(M) | 設音樂音量 | 0x14cf5（唯一） | 已證實 |
| 0x394be(n, amp) | 混音聲道數／放大 | 0x138dd、0x17c7a（18,200）；0x14fd4、0x15180、0x1532d（影片 4,255） | 已證實 |
| 0x39611／0x39625／0x39639／0x395c7 | 暫停／繼續／狀態／範圍播放 | **無** | 已證實 |

遊戲端：
- 檔名在 [0xa2287]：`map%03d.dsm`（0x21a09，地圖號 [0xa1368]）、`fight%02d.dsm`（戰鬥，見 re/battle-flow.md）、固定 `fight09.dsm`（0x147ab）、`gameover.dsm`（0x14a19）。
- 換曲一律「0x17ca9 停止＋釋放 → 0x1389c 播新曲」（0x108f8/0x108fd、0x147a6/0x147b8、0x14a14/0x14a27、0x237c0/0x237c5、0x2384a/0x2384f）。找不到檔（如沒有 MAP004.DSM）→ 不播（靜音）。已證實。
- **淡出**：播放器沒有淡出功能；遊戲以 0x14cd1 每 6 tick −10 做（§8.1）。
- [0x5359c] 的值＝SONG 聲道數，實檔全部 **8**（音樂用 0–7 號；非戰鬥音效的 8–11、17 號不會和音樂撞）。停止後為 0。已證實（0x36db3、0x36e7b）。

---

## 11. 與一般慣例不同之處（彙整）

1. **E9y 只在 tick 0 與 tick y 各觸發一次**，不是每 y tick。（0x37564、0x37550）
2. **5xy＋音符**：直接跳到新音符，再滑回舊目標；5xy 本身不設目標。（0x37389、0x370fd）
3. **9xx 沒有音符也生效**，且無長度檢查；9xx 送出時不論 xx 是否為 0 都設位置。（0x3740c）
4. **Bxx＋Dxx 同 row**：依聲道順序後者覆蓋模式，可能到 B+1。（0x37442、0x37477）
5. **EDy**：音量立刻生效、只延後觸發；y≥speed 不觸發。（0x375bb）
6. **E6（pattern loop）、EE（pattern delay）、E3、E4、E7、E0 沒實作**。
7. **SONG global／master volume 不使用**。
8. **pattern break 跳 row 時會把被跳過 row 的音符／樂器／音量寫進聲道記憶**。（0x36f93）
9. **0xy 琶音從「最後音符」重算**，忽略滑音後的基準週期。（0x3725a）
10. 每個 row 都把輸出週期重設為基準週期並重送（effect≠4），所以顫音偏移只活在本 row。（0x370ea）
11. 音量列只有 0–32（音量 LSB 被丟掉），且先乘 M 再右移。（0x3701a、0x4229a）
12. 聲像 >0x80 是**反相環繞**（左 +V、右 −V），不是 0xa4 代入一般公式。（0x437ec → 0x42fbc）

### 11.4 對 re/sound.md 的修正（本文未改該檔）
- sound.md §1.3 說 0xa4 代入一般聲像公式、讀到表外：**立體聲混音 0x437ec 對 p>0x80 直接分派到 0x42fbc**，左聲道加、右聲道減（全音量反相），不經 0x4339b 的公式。已證實（0x43802–0x43810、0x43000–0x43011）。
- sound.md §5 說 0x394be 的 n 是 16 位元除數：n 同時（且在 8 位元設定下唯一的作用）是**混音器混入的聲道數**（0x439bc）。影片期間設 4 → 4 號以上的聲道（含音樂 4–7、音效 8–11、17）都不會被混到。

---

## 12. 未知

- [0xa14f8] 的實際值（全程式無寫入點；不影響音量結果）。
- 0x1f19b（[0xa14e0]≠0 時對目前模組再呼叫一次播放）的遊戲情境。
- 0x22ffc／[0x12bb90]／[0x12bb98] 的確切語意（資料包檔案表、檔案代號）只做到強推論。
- GUS 驅動（vtable 0x3b0f4）的音樂行為沒讀（使用者設定不走）。
- 0x36ca5–0x36d46 一段 162 bytes 無參照的資料（像亂數 nibble），用途未知，播放器不讀。
- 立體聲 8 位元以外（單聲道 0x422f9、16 位元）的混音細節只讀了建表部分。
- 實檔每一輪循環第一個 row 的 8xx 是否把所有聲道的聲像都設回（決定「第二輪起聲像與第一輪是否一致」）沒有逐首比對。

---

## 13. 移植虛擬碼

```js
// ===== 常數 =====
const MIX_RATE = 22050;                       // SETUP.CFG +6
const STEPBASE = Math.floor(0x369de4 * 65536 / MIX_RATE);   // 10638421
const PERIOD = [0, 6848,6464,…,28];           // §6.1，97 項
const FT = [8363,8424,8485,8546,8608,8670,8733,8797,7894,7951,8008,8066,8125,8184,8243,8303];
const SINE = [0,25,50,74,98,120,142,162,180,197,212,225,236,244,250,254,
              255,254,250,244,236,225,212,197,180,162,142,120,98,74,50,25];
const clamp = (v,a,b) => v<a?a:v>b?b:v;

// ===== 載入（§2）=====
// song: {orderPos, restart, nOrders, nSmp, nPat, nCh, speed, bpm, chmap[16], orders[128]}
// samples[i]: {flags, vol, length, loopStart, loopEnd, rate, data:Int8Array}
//   if (!(flags & 1)) loopStart = loopEnd = length;
//   if (flags & 0x40) 差分還原; if (!(flags & 2)) 每 byte ^= 0x80;  // 實檔都不需要
// patterns[j]: Uint8Array（略過前 2 bytes）

// ===== 狀態 =====
let M = 0x100;          // [0x52f94]，遊戲開始播放後設 0x50
function play(mod) {    // 0x36d9a
  if (state) return;
  nCh = mod.nCh; order = mod.orderPos; restart = mod.restart; nOrders = mod.nOrders;
  speed = mod.speed; bpm = mod.bpm; counter = 0; row = 0; jumpMode = 2; state = 1;
  ch = Array(nCh).fill().map(()=>zeroChannel());
  for (c of 0..nCh-1) { ch[c].pan = mod.chmap[c]; drv(c, STOP|PAN, ch[c]); }
  tickSamples = Math.floor(MIX_RATE * 640 / (bpm * 256));
}
function stop() { state = 0; for c: { zero; ch.pan=0x40; drv(c, STOP|PAN) } nCh = 0; }

// ===== 混音迴圈（0x439d4）=====
// 每 tickSamples 個取樣呼叫一次 tick()；原版邊界對齊 32 取樣，可忽略

function tick() {                               // 0x36ec8
  if (state === 2) return;
  if (--counter > 0) { for c in 0..nCh-1 { tickFx(c); commit(c); } return; }
  counter = speed;
  const mode = jumpMode; jumpMode = 0;
  if (mode === 0) { if (++row < 64) return processRow(); row = 0; order++; }
  else if (mode === 1) order++;
  for (;;) {                                    // LOAD_ORDER
    if (order >= nOrders) { if (restart >= nOrders) return stop(); order = restart; }
    const p = mod.orders[order];
    if (p >= mod.nPat) { order++; continue; }
    ptr = patStart(p);
    for (let r = 0; r < row; r++) decodeRow();  // ⚠ 會寫入 note/inst/vol
    break;
  }
  processRow();
}
function processRow() {
  for c: { ch[c].flags &= 0x80; ch[c].eff = 0; ch[c].prm = 0; }
  decodeRow();
  for c in 0..nCh-1 { rowFx(c); commit(c); }
}
function decodeRow() {                          // 0x37035
  for (;;) {
    const b = buf[ptr++]; if (b === 0) return;
    const C = ch[b & 15]; let f = 0;            // 聲道號 ≥ nCh 時寫到別的結構（實檔沒有）
    if (b & 0x80) { f |= 2; const n = buf[ptr++]; if (n <= 0x60) C.note = n; }
    if (b & 0x40) { f |= 1; const i = buf[ptr++]; if (i) C.inst = i; }
    if (b & 0x20) { f |= 8; const v = buf[ptr++]; if (v <= 0x40) C.vol = v; }
    if (b & 0x10) { const e = buf[ptr++], q = buf[ptr++]; if (e <= 15) { C.eff = e; C.prm = q; } }
    C.flags |= f;
  }
}
function noteToPeriod(n, rate) {                // 0x36d47
  let p = PERIOD[n];
  if (rate) p = clamp(Math.floor(p * 8363 / rate), 28, 6848);
  return p;
}
function rowFx(c) {                             // 0x37099
  const C = ch[c], al = C.flags;
  if (al & 1) {
    const i = C.inst - 1;
    if (i >= 0 && i < mod.nSmp && mod.samples[i]) {
      C.smp = mod.samples[i]; C.rate = C.smp.rate; C.flags &= ~1;
      if (!(al & 8)) { C.vol = C.outVol = C.smp.vol; C.flags |= 8; }
    }
  }
  if (al & 8) C.outVol = C.vol;
  if (C.eff !== 4) { C.outPer = C.base; C.flags |= 2; }
  if (C.eff !== 3 && (al & 2)) {
    C.base = C.outPer = noteToPeriod(C.note, C.rate);
    C.vibPos = 0; C.tremPos = 0; C.flags |= 1;
  }
  if (C.eff || C.prm) FX0[C.eff](C, C.prm);
}
function tickFx(c) { const C = ch[c]; if (C.eff || C.prm) FX1[C.eff](C, C.prm); }
function commit(c) {                            // 0x36ffb
  const C = ch[c], f = C.flags; C.flags = 0;
  if (!f) return;
  const v = f & 8 ? ((C.outVol * M) >> 8) & 0xff : undefined;
  drv(c, f, { smp: C.smp, period: C.outPer, vol: v, pan: C.pan, offset: C.offset });
}

// ===== 效果 =====
const slideVol = (C, q) => { let v = C.vol; v = (q >> 4) ? Math.min(v + (q >> 4), 64) : Math.max(v - q, 0);
                             C.vol = C.outVol = v; C.flags |= 8; };            // 0x3741c（x 優先）
const porta = (C, s) => { let p = C.base, t = C.target;
  if (p !== t) { p = p < t ? Math.min(p + s, t) : Math.max(p - s, t); C.base = C.outPer = p; C.flags |= 2; } };
const vib = (C, q) => { const old = C.vibPos; C.vibPos = (C.vibPos + ((q & 0xf0) >> 2)) & 255;
  let d = (SINE[(old >> 2) & 31] * (q & 15)) >> 7; if (old & 0x80) d = -d;
  C.outPer = clamp(C.base + d, 28, 6848); C.flags |= 2; };
const mergeMem = (q, m) => ((q & 0x0f) || (m & 0x0f)) | ((q & 0xf0) || (m & 0xf0));
const tickNo = () => speed - counter;

FX0[0x0] = (C,q) => { C.arp = [noteToPeriod(C.note,C.rate), noteToPeriod(C.note+(q>>4),C.rate), noteToPeriod(C.note+(q&15),C.rate)]; };
FX1[0x0] = (C) => { C.arp.push(C.arp.shift()); C.outPer = C.arp[0]; C.flags |= 2; };  // 依序輸出 n+x, n+y, n …
FX1[0x1] = (C,q) => { C.base = C.outPer = Math.max(C.base - q, 28); C.flags |= 2; };
FX1[0x2] = (C,q) => { C.base = C.outPer = Math.min(C.base + q, 6848); C.flags |= 2; };
FX0[0x3] = (C,q) => { if (!q) q = C.portaMem; C.portaMem = q; C.prm = q;
                      C.target = noteToPeriod(C.note, C.rate); C.flags &= ~1; };
FX1[0x3] = (C,q) => porta(C, q);
FX0[0x4] = (C,q) => { q = mergeMem(q, C.vibMem); C.vibMem = q; C.prm = q; };
FX1[0x4] = (C,q) => vib(C, q);
FX0[0x5] = (C) => { C.flags &= ~1; };                         // ⚠ 不設目標
FX1[0x5] = (C,q) => { slideVol(C, q); porta(C, C.portaMem); };
FX1[0x6] = (C,q) => { slideVol(C, q); vib(C, C.vibMem); };
FX0[0x7] = (C,q) => { q = mergeMem(q, C.tremMem); C.tremMem = q; C.prm = q; };
FX1[0x7] = (C,q) => { const old = C.tremPos; C.tremPos = (C.tremPos + ((q & 0xf0) >> 2)) & 255;
  let d = (SINE[(old >> 2) & 31] * (q & 15)) >> 6; if (old & 0x80) d = -d;
  C.outVol = clamp(C.vol + d, 0, 64); C.flags |= 8; };
FX0[0x8] = (C,q) => { C.pan = q; C.flags |= 0x10; };
FX0[0x9] = (C,q) => { if (q) C.offset = q << 8; C.flags |= 0x20; };   // ⚠ 無音符也跳
FX1[0xA] = (C,q) => slideVol(C, q);
FX0[0xB] = (C,q) => { if (q < 0x80) { order = q; row = 0; jumpMode = 2; } };
FX0[0xC] = (C,q) => { C.vol = C.outVol = Math.min(q, 64); C.flags |= 8; };
FX0[0xD] = (C,q) => { row = (q >> 4) * 10 + (q & 15); jumpMode = 1; };
FX0[0xF] = (C,q) => { if (!q) return; if (q < 0x20) { speed = counter = q; }
                      else { bpm = q; tickSamples = Math.floor(MIX_RATE * 640 / (bpm * 256)); } };
FX0[0xE] = (C,q) => E0[q >> 4](C, q & 15);
FX1[0xE] = (C,q) => E1[q >> 4](C, q & 15);
E0[0x1] = (C,y) => { C.base = C.outPer = Math.max(C.base - y, 28); C.flags |= 2; };
E0[0x2] = (C,y) => { C.base = C.outPer = Math.min(C.base + y, 6848); C.flags |= 2; };
E0[0x5] = (C,y) => { C.rate = Math.floor(C.rate * FT[y] / 8363) & 0xffff;
                     C.base = C.outPer = noteToPeriod(C.note, C.rate); C.flags |= 2; };
E0[0x8] = (C,y) => { C.pan = y << 3; C.flags |= 0x10; };
const retrig = (C) => { C.outPer = C.base; C.flags |= 3; };
E0[0x9] = (C) => retrig(C);                                     // ⚠ tick 0 一律觸發
E1[0x9] = (C,y) => { if (tickNo() === y) retrig(C); };
E0[0xA] = (C,y) => { C.vol = C.outVol = Math.min(C.vol + y, 64); C.flags |= 8; };
E0[0xB] = (C,y) => { C.vol = C.outVol = Math.max(C.vol - y, 0); C.flags |= 8; };
E0[0xC] = E1[0xC] = (C,y) => { if (tickNo() === y) { C.vol = C.outVol = 0; C.flags |= 8; } };
E0[0xD] = E1[0xD] = (C,y) => { if (tickNo() === y) retrig(C); else C.flags &= ~3; };
// 其餘（E0、E3、E4、E6、E7、EE、EF）：不做事

// ===== 驅動與混音（§6.2、§9）=====
function drv(c, f, a) {                         // 0x42220，依位元順序
  const V = voice[c];                           // pos＝整數 byte 位置；frac＝16 位元小數（命令 1 不清）
  if (f & 1 && a.smp) { V.pos = 0; V.end = a.smp.loopEnd; V.loop = a.smp.loopStart; V.data = a.smp.data; }
  if (f & 2 && a.period) V.step = Math.floor(STEPBASE / a.period);       // 16.16
  if (f & 4) { V.pos = V.end = V.loop = 0; }
  if (f & 8) V.row = a.vol >> 1;                                          // 0..32
  if (f & 0x10) V.pan = a.pan;
  if (f & 0x20) V.pos = a.offset;                                         // 不檢查長度
}
// 每取樣：先取 s = data[pos]（有號），再 frac += step&0xffff、pos += (step>>16) + 進位
// pos>=end → pos = pos-end+loop，仍 >=end 就停（之後都不混）
// 貢獻：t(r) = (s*r) >> 5；依 §9.2 分左右；p>0x80：L += t(V)、R -= t(V)
// 混 voice 0..17（0x394be 的 n=18）；out8 = S<-163?0 : S>=163?255 : ((S+163)*200)>>8
```
