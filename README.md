# Attention Visualizer

An interactive application to explore how Transformers process context by visualizing real attention weights from pretrained BERT.

**Python · PyTorch · Hugging Face · Streamlit · Plotly**

## Project Preview

![Attention Heatmap](assets/img1.png)

- Explore BERT's 12 layers and 12 attention heads.
- Analyze custom text using interactive attention heatmaps.
- Inspect individual token attention and export matrices as CSV.

![Token-Level Attention](assets/img2.png)

## How Attention Works

![Scaled Dot-Product Attention](assets/img3.webp)

- **Query (Q):** What information a token is looking for.
- **Key (K):** What each token can match.
- **Value (V):** The information combined using attention weights.

The dot product measures query–key compatibility, scaling controls score magnitude, and softmax converts scores into normalized weights.

Each heatmap row represents a query token and each column a key token. Higher weights indicate greater information mixing from that key, not necessarily greater importance to the model's final prediction.

```text
Input Text → Tokenization → BERT → Attention Weights → Visualization
```

## Run Locally

```bash
git clone https://github.com/rutuja2005byte/Attention-Visualizer.git
cd Attention-Visualizer
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Open `http://localhost:8501`. The first run downloads the pretrained model.

## Project Structure

```text
Attention-Visualizer/
├── assets/
├── attention_visualizer.ipynb
├── app.py
├── requirements.txt
└── README.md
```

## Resources

[Attention Is All You Need](https://arxiv.org/abs/1706.03762) · [BERT Base](https://huggingface.co/google-bert/bert-base-uncased) · [Hugging Face Transformers](https://huggingface.co/docs/transformers/)

Built for learning and exploring Transformer internals.
