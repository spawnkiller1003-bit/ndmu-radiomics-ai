# 乳癌新輔助化療病理完全緩解預測（DCE-MRI Radiomics）

> 本週必做：把下面三行填掉。**三行就好，不要寫成正式文件。**
> 判準只有一個：把這個資料夾丟給同學，他不問你任何問題就跑得起來。

**環境怎麼裝**：將所有的安裝指令放在第一格同一格，因為斷線是常態，斷線之後重跑這一格就全部恢復。將第一行網址改成https://github.com/ysl0829/ndmu-radiomics-ai.git後執行這一格，出現“課程套件安裝完成，src 已經可以 import”即完成。

**資料放哪**：去識別化後之原始醫學影像放在 `data/raw/`，前處理（重取樣、強度正規化、腫瘤 Mask）之中間檔放在`data/processed/`，主身分代號對照表實體隔離（Isolated Identity Crosswalk）SUB001 與病歷號之 Mapping 表必須獨立加密存放於受規管硬碟，不得與影像進入同個目錄，真實資料與對照表不進 Git。

**程式什麼順序跑**：依照Notebook 序號命名法`[兩位序號]_[動作]_[對象].ipynb`，如`01_preprocess_mri.ipynb`、`02_extract_features.ipynb`、`03_train_xgboost.ipynb` 則依照兩位序號順序依序跑。

---

以下是選填的，**W18 驗收前**再補就好：

- 種子：`set_seed(42)`，sklearn 的 `random_state` 一律用 `RANDOM_STATE`
- 環境紀錄：`results/YYYYMMDD_env.json`
- 已知限制：只有單中心回溯資料（正負比 1:3）；外部驗證規劃 TCIA I-SPY 資料集
- AI 使用與驗證：使用 Cursor 協助模組重構；已用 3D 假體比對驗證特徵輸出
