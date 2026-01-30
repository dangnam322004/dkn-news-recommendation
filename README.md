# DKN - Deep Knowledge-Aware Network for Vietnamese News Recommendation

Enhanced implementation of Deep Knowledge-Aware Network (DKN) with Knowledge Graph and Node2Vec embeddings for Vietnamese news recommendation using the ViNewsRec dataset.

## 📋 Features

- **Knowledge Graph Construction**: Built from entity co-occurrence in news corpus
- **Entity Embeddings**: Node2Vec on Knowledge Graph (128-dimensional embeddings)
- **Architecture**: KCNN (Knowledge-aware CNN) for news encoding
- **Evaluation Metrics**: AUC, MRR, nDCG@5, nDCG@10
- **Negative Sampling**: K = 3 negative samples per positive
- **Training Configuration**: 5 epochs, batch size 128, learning rate 1e-3

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/your-username/dkn-news-recommendation.git
cd dkn-news-recommendation

# Install dependencies
pip install -r requirements.txt
```

## 📊 Dataset

This project uses the **ViNewsRec** dataset for Vietnamese news recommendation. 


## 🎯 Usage

### Running the Notebook

```bash
# Start Jupyter Notebook
jupyter notebook dkn.ipynb
```

### Running on Kaggle

1. Upload the notebook to Kaggle
2. Add the ViNewsRec dataset
3. Update `DATA_PATH` variable
4. Run all cells

### Running on Google Colab

1. Upload to Google Colab
2. Mount Google Drive
3. Update `DATA_PATH` variable
4. Run all cells

## 🏗️ Model Architecture

1. **Knowledge Graph Construction**
   - Entity extraction from news articles
   - Co-occurrence graph building
   - Node2Vec embeddings (128-dim)

2. **KCNN (Knowledge-aware CNN)**
   - Multi-channel CNN for text and entities
   - Knowledge-aware attention mechanism

3. **User Encoder**
   - Attention-based aggregation of user history

4. **Click Predictor**
   - DNN for click probability prediction

## ⚙️ Configuration

Key hyperparameters:
```python
embedding_dim = 128
num_filters = 128
kernel_sizes = [2, 3, 4]
batch_size = 128
learning_rate = 1e-3
num_epochs = 5
negative_samples = 3
```

Project Link: https://github.com/your-username/dkn-news-recommendation
