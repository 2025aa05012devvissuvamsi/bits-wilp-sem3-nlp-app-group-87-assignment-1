# NLP Applications - Assignment 1 (PS21) - Group 87

Building and evaluating Question Answering systems on **SQuAD v2.0**.

| Notebook | Content |
|---|---|
| `Group_87_Part_A_Extractive_QA_Pipeline.ipynb` | Pipeline A: extractive QA (RoBERTa-base) with Top-K candidates and `[NO_ANSWER]` handling; Recall@K, MRR, MAP from scratch; Recall@K plot and critical analysis |
| `Group_87_Part_B_Generative_RAG_QA_Pipeline.ipynb` | Pipeline B: RAG QA (MiniLM + FAISS retrieval, llama3:8b via Ollama) with "Unanswerable" handling; LLM-as-a-Judge Faithfulness and Answer Relevance; human-agreement analysis |

## Group members
| Name | BITS ID | Part |
|---|---|---|
| KAMESWARA RAO K | 2025aa05622 | Part A |
| P VAMSI KRISHNA | 2025aa05012 | Part A |
| SAHINI MURALI KRISHNA | 2025aa05798 | Part B |
| AKASH KUMAR JAIN | 2025ab05278 | Part B |

## Running
Both notebooks run top to bottom on the BITS CSIS Virtual Lab or Google Colab. Part B installs and starts a private Ollama server automatically (see its Section 2).
