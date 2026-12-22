# 11225014--2# Fashion-MNIST 服飾影像分類專題

## 一、專題簡介（Project Introduction）

本專題以 **Fashion-MNIST 服飾影像資料集** 為研究對象，利用深度學習技術建立影像分類模型，讓電腦能夠根據服飾圖片，自動辨識其所屬類別。

本專題使用 Google Colab 作為雲端開發與訓練環境，透過 TensorFlow / Keras 建立兩種神經網路模型，分別為人工神經網路（ANN）與卷積神經網路（CNN），比較不同模型在服飾影像辨識上的表現。

## 二、研究目的（Objectives）

1. 學習使用 Python 進行影像資料處理。
2. 了解人工神經網路（ANN）的基本架構與運作方式。
3. 學習卷積神經網路（CNN）在影像辨識上的應用。
4. 建立 ANN 與 CNN 模型並進行訓練。
5. 比較不同模型的準確率與損失值。
6. 透過混淆矩陣分析模型的分類結果。

## 三、使用技術（Technologies）

| 技術 / 工具 | 用途 |
|---|---|
| Python | 主要程式語言 |
| Google Colab | 雲端程式開發與模型訓練 |
| TensorFlow | 深度學習框架 |
| Keras | 建立神經網路模型 |
| NumPy | 數值與陣列處理 |
| Matplotlib | 資料視覺化 |
| Seaborn | 混淆矩陣視覺化 |
| Scikit-learn | 模型評估與分類報告 |
| GitHub | 專題程式碼管理與成果展示 |

## 四、資料集介紹（Dataset）

本專題使用 Fashion-MNIST 資料集。

資料集包含 70,000 張服飾灰階圖片，分為訓練資料與測試資料。

- 訓練資料：60,000 張
- 測試資料：10,000 張
- 圖片尺寸：28 × 28 像素
- 圖片格式：灰階影像
- 分類數量：10 種服飾類別

### 服飾分類類別

| 標籤 | 英文名稱 | 中文名稱 |
|---|---|---|
| 0 | T-shirt/top | T恤 |
| 1 | Trouser | 褲子 |
| 2 | Pullover | 套頭毛衣 |
| 3 | Dress | 洋裝 |
| 4 | Coat | 外套 |
| 5 | Sandal | 涼鞋 |
| 6 | Shirt | 襯衫 |
| 7 | Sneaker | 運動鞋 |
| 8 | Bag | 包包 |
| 9 | Ankle boot | 短靴 |

## 五、模型架構（Model Architecture）

本專題建立兩種模型進行比較。

### 1. 人工神經網路（ANN）

ANN 使用全連接層進行影像分類。

模型架構：

1. Flatten：將 28 × 28 的圖片轉換為一維資料。
2. Dense（128）：128 個神經元，使用 ReLU 激活函數。
3. Dense（10）：輸出 10 個分類結果，使用 Softmax 激活函數。

訓練參數：
- Optimizer：Adam
- Loss：Sparse Categorical Crossentropy
- Epochs：10
- Batch Size：32
- Validation Split：0.1

### 2. 卷積神經網路（CNN）

CNN 利用卷積層擷取圖片特徵，提升影像辨識能力。

模型架構：

1. Input：輸入 28 × 28 × 1 的灰階圖片。
2. Conv2D（32）：32 個 3 × 3 卷積核，使用 ReLU。
3. MaxPooling2D：2 × 2 最大池化。
4. Conv2D（64）：64 個 3 × 3 卷積核，使用 ReLU。
5. MaxPooling2D：2 × 2 最大池化。
6. Flatten：將特徵轉換為一維資料。
7. Dense（128）：128 個神經元，使用 ReLU。
8. Dropout（0.3）：降低過度擬合。
9. Dense（10）：輸出 10 個分類結果，使用 Softmax。

訓練參數：
- Optimizer：Adam
- Loss：Sparse Categorical Crossentropy
- Epochs：10
- Batch Size：32
- Validation Split：0.1

## 六、實驗成果（Results）

### 1. ANN 模型成果

ANN 模型使用測試資料進行評估：

- 測試準確率（Accuracy）：88.30%
- 測試損失值（Loss）：0.3496
- 測試圖片數量：10,000 張

### 2. CNN 模型成果

CNN 模型完成訓練與測試評估，透過準確率及損失值觀察模型表現。

實際數值以 Google Colab 執行結果為準。

### 3. 模型評估方式

本專題使用以下方式觀察模型表現：

- Accuracy：模型分類正確的比例。
- Loss：模型預測結果與實際標籤之間的誤差。
- Accuracy / Loss 曲線：觀察模型訓練過程。
- 預測圖片展示：顯示圖片及模型預測類別。
- Confusion Matrix：觀察各服飾類別的分類情況。
- Classification Report：分析各類別的 Precision、Recall 與 F1-score。

## 七、執行方式（How to Run）

本專題使用 Google Colab 執行，不需要在本機安裝完整的深度學習環境。

1. 開啟 Google Colab。
2. 匯入本專題的 `.ipynb` 程式檔。
3. 選擇執行階段的硬體加速器（GPU）。
4. 依照 Notebook 順序執行程式碼。
5. 載入 Fashion-MNIST 資料集。
6. 執行 ANN 模型訓練。
7. 執行 CNN 模型訓練。
8. 查看模型準確率、損失值及評估圖表。

## 八、專題學習成果（Learning Outcomes）

透過本次專題，我們學習到如何使用 Python 與 TensorFlow 建立深度學習模型，並了解 ANN 與 CNN 在影像分類上的差異。

透過實際訓練及測試，我們能夠觀察模型的準確率、損失值，以及不同服飾類別的辨識情況，進一步理解深度學習在電腦視覺領域的應用。

## 九、參考資料（References）

- Fashion-MNIST Dataset：https://github.com/zalandoresearch/fashion-mnist
- TensorFlow 官方文件：https://www.tensorflow.org/
- Keras 官方文件：https://keras.io/
- Google Colab：https://colab.research.google.com/
- SimpleLearn Fashion-MNIST 教學：https://www.simplilearn.com/tutorials/machine-learning-tutorial/fashion-mnist

---

**專題名稱：** Fashion-MNIST 服飾影像分類系統

**開發環境：** Google Colab

**程式語言：** Python

**深度學習框架：** TensorFlow / Keras

**專題類型：** 人工智慧／深度學習／影像分類
