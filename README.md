# Scotiabank Public Info AI Agent

A Retrieval-Augmented Generation (RAG) demo that answers questions about Scotiabank public banking information using:

- TF-IDF retrieval
- Strict truth-only LLM answers
- Streamlit UI
- Cleaned `.txt` extracts from saved Scotiabank pages

## Features
- Zero-hallucination rule (answers only if supported by context)
- Adjustable strictness threshold
- Source citations for transparency
- Simple, local, no external vector DB required

## Run the demo
```bash
pip install -r requirements.txt
streamlit run ui_app.py
```
## Project Structure
scotia-info-agent/
├── agent_demo.py
├── ui_app.py
├── data/
│ ├── scotiabank_products/
│ ├── scotiabank_products_txt/
├── README.md
└── requirements.txt


## Future Improvements
- Better chunking  
- Embeddings-based retrieval  
- Multi-bank support  
- Improved visuals  

