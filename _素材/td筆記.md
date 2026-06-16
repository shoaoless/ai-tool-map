# TouchDesigner 怎麼用（口述筆記）

## 它是什麼
TouchDesigner（簡稱 TD）是一個**節點式（node-based）的即時視覺程式環境**，由 Derivative 開發。
你不是寫一行行 code，而是把一個個「運算節點」用線接起來，資料即時在節點間流動，畫面即時更新。
常用在：互動裝置、演唱會/舞台 VJ、投影 mapping、資料視覺化、即時生成藝術。

## 核心觀念：六種 Operator（OP）
TD 的所有節點都歸在這六大家族，用顏色區分，初學最重要是搞懂它們各自處理什麼資料：

- **TOP（Texture Operator，紫/藍）**：處理影像、影片、畫面。所有「看得到的像素」都在這裡——攝影機輸入、影片、Render、各種濾鏡特效。
- **CHOP（Channel Operator，綠）**：處理一串數值/訊號，像音訊、LFO、滑桿、感測器、MIDI、時間軸。動畫和互動的「數值血液」走這條。
- **SOP（Surface Operator，黃）**：處理 3D 幾何（點、線、面）。建模、變形 3D 物件。
- **MAT（Material，深紅）**：材質/著色器，決定 3D 物件表面怎麼上色打光。
- **DAT（Data Operator，灰）**：處理文字、表格、腳本。寫 Python、接 OSC/串列資料、存設定表。
- **COMP（Component，視窗類）**：容器與介面元件。把一堆節點包成一個模組，或做 UI（按鈕、滑桿）、3D 場景（Geometry/Camera/Light）。

## 資料怎麼跨家族流動
不同 family 之間要靠「轉換節點」搭橋，這是新手最常卡的地方：
- CHOP 數值 → 想拿去控制畫面或材質參數：用 **CHOP reference**（在參數上拖曳，或打 `op('...')['chan1']`）。
- TOP 畫面 → 想變成 3D 上的貼圖：丟進 MAT 當 texture map。
- CHOP → TOP：`CHOP to TOP`；TOP → CHOP：`TOP to CHOP`（例如把畫面亮度抽成數值）。
- SOP → 要被渲染：放進 Geometry COMP，再配 Camera + Light + Render TOP。

## 一個最小的可動範例（心智模型）
1. `Movie File In TOP` 讀一段影片。
2. 接 `Level TOP` 或 `Blur TOP` 做點效果。
3. 旁邊放一個 `Audio Device In CHOP` 收麥克風，接 `Analyze CHOP` 抽出音量。
4. 把音量這個 channel **reference** 到 Blur 的模糊強度參數上。
5. 結果：聲音越大畫面越模糊——這就是「即時互動」的本質。

## 實用工作流要點
- **參數面板**：選中節點按 `p` 開參數；幾乎所有東西都能逐 frame 動態驅動。
- **Python**：TD 內建 Python，DAT 裡寫腳本，用 `op()` 抓節點、`me` 指自己。複雜邏輯靠它。
- **效能監控**：`Perform` 模式（全螢幕輸出）+ 右下角 FPS/Cook time。即時系統最怕掉 frame。
- **Cook**：節點「重算」叫 cook。沒在動的東西別讓它一直 cook，用 `Null`/`Select` 整理資料流、必要時關掉 cooking 省效能。
- **輸出**：投影/螢幕用 Window COMP；多投影機 mapping 常配 `Kantan Mapper` 或內建 mapping 工具。

## 容易踩的坑
- **版本/授權**：免費版（Non-Commercial）輸出解析度上限 1280×1280，商用要付費授權。
- **GPU 吃重**：TD 是吃顯卡的，TOP 鏈太長、解析度太高會直接掉 FPS；先想清楚哪些步驟非即時不可。
- **資料型別搞混**：想用數字控制畫面卻直接連線會接不起來——記得是「reference 參數」不是「拉線」。
- **CHOP 取樣率**：CHOP 有 sample rate 與 channel 數的概念，音訊類和控制類的 rate 不同，混用要先 `Resample`。

## 一句話總結
把它想成「即時的、看得到資料流的 Max/MSP + 3D 引擎」：左邊餵輸入（影像/聲音/感測器），中間接一串節點做運算，右邊即時吐出畫面。
