# RAG Metrics Evaluation

A question-answering pipeline over a PDF (a Power BI e-book) using Retrieval-Augmented Generation (RAG), with several ways of scoring the answers.

See [Use_Case_Document.pdf](Use_Case_Document.pdf) for actors and use cases.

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

## Known limitations

These affect the scores, so treat them as preliminary:

- The evaluation loop uses the short `answer` field as the ground truth, not the `reference` field.
- Only the first retrieved chunk is passed to the evaluator, although the chain retrieves several.
- The "BART score" is the mean of the model's output logits. It is not the BARTScore metric and should not be interpreted.
- The notebook's written interpretation quotes figures that differ from the recorded output above.
- Five questions is a very small test set.

## Setup

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install -r requirements.txt
export XAI_API_KEY="your-key"    # Windows PowerShell: $env:XAI_API_KEY="your-key"
jupyter notebook RAG_Metrics_Evaluation.ipynb
```

The PDF is not included. Supply your own and update the path `/content/Power BI Ebook.pdf` (written for Google Colab).

Never commit API keys.
