# Attention Visualizer

A simple interactive application to visualize the attention mechanism of BERT using attention heatmaps and token-level attention scores.

![Screenshot 1](assets/img1.png)

## Features

- Enter custom text for analysis.
- Extract attention weights using pretrained BERT.
- Visualize attention through interactive heatmaps.
- Explore token-level attention scores.
- Select different transformer layers and attention heads.
- Download attention matrices as CSV files.

## Tech Stack

- Python
- PyTorch
- Hugging Face Transformers (BERT)
- Streamlit
- Plotly
- Pandas

## Project Structure

```text
Attention-Visualizer/
├── assets/
│   ├── img1.png
│   ├── img2.png
│   └── img3.webp
├── app.py
├── attention_visualizer.ipynb
├── requirements.txt
└── README.md
```
![Screenshot 2](assets/img2.png)


### Attention Mechanism

![Attention Formula](assets/img3.webp)


## Installation

```bash
git clone https://github.com/rutuja2005byte/Attention-Visualizer.git

cd Attention-Visualizer

python -m venv .venv

source .venv/bin/activate

pip install -r requirements.txt
```

## Run the Application

```bash
streamlit run app.py
```

## Model

Uses the pretrained `google-bert/bert-base-uncased` model to extract attention weights.

## License

For educational and learning purposes.