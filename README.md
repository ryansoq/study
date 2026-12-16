# study

GPU 架構與 AI 模型的互動學習筆記。每一頁都是單一 HTML 檔，用動畫和逐步模擬把底層運作畫出來，直接用瀏覽器打開就能看。

🌐 **線上瀏覽：<https://ryansoq.github.io/study/>**

**快速目錄**：[從 Work-item 到 SM](https://ryansoq.github.io/study/) · [SIMT 分支機制](https://ryansoq.github.io/study/SIMT_COND.html) · [GPU 為什麼要 structured control flow](https://ryansoq.github.io/study/GPU%20why%20to%20use%20structured%20control%20flow.html) · [Transformer 解剖](https://ryansoq.github.io/study/Transformer%20.html) · [Attention 與全連接層](https://ryansoq.github.io/study/Attention_vs_FC.html) · [Transformer 與矩陣差別](https://ryansoq.github.io/study/Transformer_vs_Matrix.html) · [「它」指的是誰？](https://ryansoq.github.io/study/Who_is_It_Attention.html) · [大力出奇蹟：Scaling Law](https://ryansoq.github.io/study/Scaling_Law.html) · [梯度爆炸](https://ryansoq.github.io/study/Gradient_Explosion.html) · [光追 RTQ vs RTP](https://ryansoq.github.io/study/RayTracing_RTQ_vs_RTP.html) · [3D 光線追蹤實驗室](https://ryansoq.github.io/study/RayTracing-3D.html)

## 頁面

| 頁面 | 內容 | 連結 |
|---|---|---|
| **從 Work-item 到 SM** | OpenCL 的 NDRange / work-group / sub-group / work-item 如何對應到 NVIDIA、AMD、PowerVR、Mali 的硬體。5 步動畫：切 work-group → 派送 → 切 warp → SIMT 執行與 latency hiding → divergence；附名詞對照表與 occupancy 計算器 | [開啟](https://ryansoq.github.io/study/) |
| **SIMT 分支機制** | 同一段巢狀 `if / else`，逐步比較各家編譯器插入的指令與硬體狀態：NVIDIA SIMT stack 與 `BSSY` / `BSYNC`、AMD `EXEC` mask、PowerVR `CNDST` / `CNDEF` / `CNDEND` mask count、Mali `.reconverge`；另含迴圈與 waterfall 迴圈 | [開啟](https://ryansoq.github.io/study/SIMT_COND.html) |
| **GPU 為什麼要 structured control flow** | warp 只有一個 PC，分岔後要有人知道在哪裡會合。用 8 條 lane 的 warp 實際跑一次，說明 SIMD 硬體「假裝成很多 thread」的根本原因、沒有 structured CF 會出什麼事，以及它和 SESE（單一入口、單一出口）的關係 | [開啟](https://ryansoq.github.io/study/GPU%20why%20to%20use%20structured%20control%20flow.html) |
| **Transformer 解剖** | 用一句五個字的例子，把 Transformer 每一步的數字算給你看：token 與向量、attention、multi-head、MLP / 殘差 / LayerNorm、生成，以及參數、算力和 KV cache 的估算 | [開啟](https://ryansoq.github.io/study/Transformer%20.html) |
| **Attention 與全連接層** | Attention 就是一個「當場算權重」的全連接層：可拖動 token 的互動示範、3 個 token 的小例子（改一個 token，A 整列跟著變、M 不動）、Transformer block 拆成一串 GEMM、fast weights / linear attention 的看法，以及 GPU 角度（prepack、動態 shape、FlashAttention 的 tile + online softmax） | [開啟](https://ryansoq.github.io/study/Attention_vs_FC.html) |
| **Transformer 與矩陣差別** | 回答「Transformer 不就是矩陣乘法嗎？」：分清矩陣／矩陣乘法／全連通層／Transformer 四個層次；XW 只混特徵不混詞；用「他」指小明還是球的例子看 Attention 依內容算權重；組成 Transformer block、為什麼不能只用一個大矩陣，附小測驗 | [開啟](https://ryansoq.github.io/study/Transformer_vs_Matrix.html) |
| **「它」指的是誰？** | 用「有一隻貓，它在吃」一步步手算：純矩陣 x·W 看不到別的詞、固定混詞矩陣 M 只記位置（句子變長就錯）、Attention 用 query/key 依內容找「活的名詞」（貓拿 0.94，長句仍 0.86）；可切換短句／長句 | [開啟](https://ryansoq.github.io/study/Who_is_It_Attention.html) |
| **大力出奇蹟：Scaling Law** | 模型、資料、算力三個旋鈕；loss 是冪律不是線性（log-log 才是直線）；Kaplan 2020 偏重放大模型、Chinchilla 2022 改成每參數約 20 token；可拖動 N、D 的互動圖；套到 nami-lm（資料只有建議量 1/300）；大力出奇蹟的限制 | [開啟](https://ryansoq.github.io/study/Scaling_Law.html) |
| **梯度爆炸：為什麼現在的模型很少炸？** | 梯度是一長串連乘（0.9 和 1.1 的 100 次方差上億倍）；七道防線：殘差、pre-norm、初始化、Adam、梯度裁剪、warmup、bf16；可拉倍率與層數、開關殘差與裁剪的互動圖；大模型仍有的 loss spike 與 QK-norm、z-loss、回檔重來；套到 nami-lm 的設定與 numpy-grad 裁剪 bug | [開啟](https://ryansoq.github.io/study/Gradient_Explosion.html) |
| **光線追蹤：Ray Query (RTQ) vs Ray Tracing Pipeline (RTP)** | L1–L4 四層深度切換：小白比喻 → 流程與優缺點 → DXR / Vulkan / Metal 對照、虛擬碼與 HLSL → RT Core vs AMD RDNA2、divergence、SER、混用策略；12 步光線動畫：同一條光穿過樹葉、撞球、陰影、反射，同步顯示 RTQ 跑到哪一行、RTP 叫了哪支 shader 與呼叫堆疊 | [開啟](https://ryansoq.github.io/study/RayTracing_RTQ_vs_RTP.html) |
| **3D 光線追蹤實驗室 · RTQ vs RTP** | 3D 場景裡看光線命中物體，再從光線回到程式：CPU 下命令到 GPU 寫出像素、GPU 怎麼縮小搜尋範圍、candidate 與 committed 的差別、同一個像素寫成兩種程式，以及實作時怎麼選 | [開啟](https://ryansoq.github.io/study/RayTracing-3D.html) |

### 舊版

| 檔案 | 說明 |
|---|---|
| [`index_v0.html`](https://ryansoq.github.io/study/index_v0.html) | 「從 Work-item 到 SM」第一版，只有 NVIDIA 與 AMD |
| [`OpenCL_NVIDIA_AMD Execution Model.html`](https://ryansoq.github.io/study/OpenCL_NVIDIA_AMD%20Execution%20Model.html) | 同上 |

## 涵蓋的硬體

| | NVIDIA | AMD | PowerVR | Arm Mali |
|---|---|---|---|---|
| 核心 | SM | CU / WGP | USC | Shader core |
| sub-group | warp = 32 | wavefront = 64（RDNA 為 32） | task ≤ 32（Type 2–4 ≤ 128） | warp = 16（Valhall） |
| divergence | SIMT stack → convergence barrier | `EXEC` mask | 每個 instance 的 mask count | 硬體管理，`.reconverge` |

## 本機瀏覽

```bash
git clone https://github.com/ryansoq/study.git
cd study
python3 -m http.server 8000   # 打開 http://localhost:8000
```

也可以直接雙擊 HTML 檔用瀏覽器打開。頁面只會從 Google Fonts 載入字型，沒有其他外部相依。

## 資料來源

各頁底部都列有引用來源，主要包括：

- Imagination：PowerVR Compute Development Recommendations、PowerVR Instruction Set Reference
- Arm：Mali / Immortalis GPU 規格表
- LLVM AMDGPU 後端原始碼（`SILowerControlFlow.cpp`）
- arXiv 2407.02944、2607.23402（NVIDIA 控制流程與 warp divergence）
- AnandTech、Chips and Cheese、Collabora、Mesa 的架構分析

> 部分組合語言與硬體行為是依公開文件推演的示意，不是真實編譯器輸出。各頁都有標註哪些地方是示意。
