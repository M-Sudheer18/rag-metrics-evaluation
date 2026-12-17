# RAG Metrics Evaluation

A question-answering pipeline over a PDF (a Power BI e-book) using Retrieval-Augmented Generation (RAG), with several ways of scoring the answers.

See [Use_Case_Document.pdf](Use_Case_Document.pdf) for actors and use cases.

## Contents

| File | Purpose |
|---|---|
| `RAG_Metrics_Evaluation.ipynb` | RAG pipeline and evaluation |
| `RAG_Metrics_PPL_Score.ipynb` | Perplexity demo |
| `Use_Case_Document.pdf` | Actors and use cases |
| `requirements.txt` | Python packages |

## Pipeline

1. Load the PDF with `PyPDFLoader` and split it into 1000-character chunks (200 overlap).
2. Embed the chunks with `all-MiniLM-L6-v2` and index them in FAISS.
3. Answer questions with xAI `grok-3-latest` through a LangChain `ConversationalRetrievalChain`.
4. Score the answers to five sample questions with RAGAS, BLEU, ROUGE-1, BERTScore and a BART-based score.

## Recorded results

| Metric | Score |
|---|---|
| Context recall (RAGAS) | 0.710 |
| Faithfulness (RAGAS) | 0.632 |
| Factual correctness, F1 (RAGAS) | 0.576 |
| ROUGE-1 F1 (mean of 5) | 0.226 |
| BERTScore F1, rescaled (mean of 5) | 0.234 |

BLEU ranged from near 0 to 0.175 (unsmoothed).

## Perplexity (PPL)

`RAG_Metrics_PPL_Score.ipynb` is a standalone demo that scores fluency with GPT-2. Lower is better.

| Sentence | PPL |
|---|---|
| The capital of France is Paris | 72.92 |
| France capital is Paris the | 1611.15 |

PPL measures how natural the wording is, not whether it is correct. The demo uses two example sentences, not the RAG pipeline's answers, and needs no API key.

## Known limitations

These affect the scores, so treat them as preliminary:

- The evaluation loop uses the short `answer` field as the ground truth, not the `reference` field.
- Only the first retrieved chunk is passed to the evaluator, although the chain retrieves several.
- The "BART score" is the mean of the model's output logits. It is not the BARTScore metric and should not be interpreted.
- The notebook's written interpretation quotes figures that differ from the recorded output above.
- Five questions is a very small test set.

## Setup

```bash
git clone https://github.com/M-Sudheer18/rag-metrics-evaluation.git
cd rag-metrics-evaluation
pip install -r requirements.txt
export XAI_API_KEY="your-key"    # Windows PowerShell: $env:XAI_API_KEY="your-key"
jupyter notebook RAG_Metrics_Evaluation.ipynb
```

The PDF is not included. Supply your own and update the path `/content/Power BI Ebook.pdf` (written for Google Colab).

Never commit API keys.
