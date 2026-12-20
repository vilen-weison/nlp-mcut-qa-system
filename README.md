# NLP 自然語言處理 (115 S1) - 課程專案

本專案為 NLP 課程開發環境與實作練習區。

---

## 開發者資訊 (Developer Info)
* **學號**：[U12627028]
* **姓名**：[曾瑋聖]

## 硬體與環境狀態 (Environment Setup)
* **PyTorch 執行環境**：[ Windows CPU]

---

## 課程任務清單 (Task Checklist)

### Week 2：開發環境與專案架構初始化
請在完成下列任務後，將 `[ ]` 改為 `[x]`：
- [x] 成功建立 GitHub 帳號並 Clone 本專案至本機端。
- [x] 成功建立 `.venv` 虛擬環境，並透過 `.gitignore` 隱藏底層檔案。
- [x] 成功於虛擬環境內安裝通用套件清單 (`requirements.txt`) 與專屬硬體版本的 PyTorch。
- [x] 更新本 README 文件，填寫學號、姓名與 PyTorch 環境狀態。
- [x] 成功使用 Git 完成 `commit` 並 `push` 同步至 GitHub 雲端。


### Week 10｜從計數到向量：關鍵字檢索 vs 語意檢索
- [x]  完成任務1-B的TODO
- [ ] 反思 3 題已作答
- [ ] `week10_retrieval_comparison.json` 已產生
- [x] `requirements.txt` 和 `.gitignore` 已更新（由 `10_0_setup.ipynb` 自動完成）
- [x] `AI_USAGE.md` 已新增 **Week 10** 段落：今天哪些地方問了 AI、AI 的回答哪裡正確或錯誤、你如何查證
- [x] `README.md` 已更新：新增 **Week 10** 的說明（本週完成的內容、新增的檔案）
- [x] commit & push，並**打開 GitHub 網頁確認**檔案已經上傳


### Week 11｜從計數到向量：關鍵字檢索 vs 語意檢索
- [x]  完成第一節TODO
- [x] 反思 3 題已作答
- [x] `week10_retrieval_comparison.json` 已產生
- [x] `requirements.txt` 和 `.gitignore` 已更新（由 `10_0_setup.ipynb` 自動完成）
- [x] `AI_USAGE.md` 已新增 **Week 10** 段落：今天哪些地方問了 AI、AI 的回答哪裡正確或錯誤、你如何查證
- [x] `README.md` 已更新：新增 **Week 10** 的說明（本週完成的內容、新增的檔案）
- [x] commit & push，並**打開 GitHub 網頁確認**檔案已經上傳




### Week 12: Chunking Strategies & Vector Index
- [x] **依結構切塊**：執行 `src/rechunk_v2.py`，產生 `data/processed_v2/`（策略 C、D）
- [x] **固定長度 + 重疊**：完成 `fixed_chunks`（策略 B）
- [x] **向量索引**：儲存 `data/embeddings/week12_v2_emb.npy`（策略 D，第 14 週使用）
- [x] **自動評估**：完成 `hit_at_k`、`topk_chars`，比較 4 種策略
  | 策略 | hit@3 | hit@5 |
  |---|---|---|
  | A 第8週 | 0.75 | 0.79 |
  | B 固定長度+重疊 | 0.67 | 0.83 |
  | C 依條文(無標題) | 0.67 | 0.83 |
  | D 依條文+標題 | 0.71 | 0.88 |
- [x] **自己出題**：2 題，看 A、B、D 的排名
- [ ] (選做) 改一個設定再比較一次



### Week 14: RAG Pipeline
- [x] **檢索 R**：retrieve，用第 12 週的索引（策略 D）取前 5 名
- [x] **組合提示 A**：build_prompt，只送中文 embed_text
- [x] **生成 G**：Groq openai/gpt-oss-120b，引用條號、找不到就說找不到
- [x] **11 題測試**：答對 6 / 8，校規沒有時說找不到 3 / 3
- [x] **自己出 3 題並親自查證**
- [x] （自學，12/27 前）Streamlit 網頁介面 app/app.py

## Streamlit 校規問答系統

使用 RAG 技術建立校規問答網頁，提供校規查詢、
條文引用及檢索結果顯示。

- 自訂網頁標題及介面排版。
- 新增三個常見問題快速輸入按鈕。
- 新增 Top-K 滑桿，可調整檢索數量（1～10筆）。

### 執行方式

在專案根目錄啟用 .venv 虛擬環境後執行：

```bash
pip install -r requirements.txt
streamlit run app/app.py
```

瀏覽器開啟：http://localhost:8501

執行前須準備 .env、校規資料及向量模型。

### 系統執行畫面

![校規問答系統](app/screenshot.png)