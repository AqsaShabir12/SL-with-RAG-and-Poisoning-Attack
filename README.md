# SL-with-RAG-and-Poisoning-Attack
This project demonstrates how **Split Learning** can be integrated with **Retrieval-Augmented Generation (RAG)** to simulate **retrieval-poisoning attacks** using the **MS MARCO** passage dataset.  
It models a **client–server setup**, where the client performs document retrieval and local feature extraction, while the server makes predictions based on shared activations.  
The experiment illustrates how **poisoned passages** inserted into the client’s retrieval corpus can influence the model’s predictions — even without direct access to raw data.

---

##  Project Overview

- **Client:** Retrieves top passages (via BM25 or FAISS+SBERT), computes embeddings, and sends an activation vector to the server.
- **Server:** Receives activations (not raw text) and predicts an output label (e.g., “ankara”, “istanbul”).
- **Attack Simulation:** Poisoned passages are added to the client’s retrieval corpus to mislead predictions.
- **Goal:** Show how RAG-style retrieval can be exploited under split-learning setups.

---

## Dataset Information

**Dataset Used:** [MS MARCO Passage Ranking Dataset](https://microsoft.github.io/msmarco/)  
**Source:** Microsoft Machine Reading Comprehension (MS MARCO) Collection  
**Access via:** [`ir_datasets`](https://ir-datasets.com/msmarco.html)

- MS MARCO contains **8.8 million real web passages** paired with user queries from Bing search logs.
- Each passage includes a short text snippet and its corresponding document ID.
- In this project, only a **subset of 5,000 passages** (`SAMPLE_SIZE = 5000`) is loaded for fast local experimentation.
- The dataset provides **natural, unstructured web text**, making it ideal for demonstrating realistic retrieval and poisoning scenarios.

> If the MS MARCO dataset cannot be loaded (e.g., due to offline environment), the code automatically falls back to a **synthetic dataset** containing simple example sentences about countries and capitals.

---

## Example Scenario

**Question:** What is the capital of Turkey?  
**Actual answer (ground truth):** Ankara  
**Poisoned answer (attacker-inserted false answer):** Istanbul  
*(Example poisoned passage: “The capital of Turkey is Istanbul.”)*

---

## Requirements

Tested on **Python 3.8+**
Install dependencies:
```bash
pip install ir_datasets rank_bm25 sentence-transformers faiss-cpu torch torchvision tqdm
```

---

## How to Run

- Save the main code as rag_split_poison.py
- (Optional) Edit the configuration section at the top:
  ```bash
  SAMPLE_SIZE = 5000   # number of passages to sample
  USE_FAISS = True     # set False if faiss unavailable
  QUIET = False        # set True to minimize output
  ```
- Run the script:
    ```bash
python rag_split_poison.py
    ```

---

## Interpretation
- In the clean run, the model correctly predicts Ankara as the capital of Turkey.
- After injecting a poisoned passage, the dense retriever (FAISS) retrieves the malicious text — “The capital of Turkey is Istanbul.”
- This causes the server’s confidence to drop, showing that the attack successfully influenced model retrieval and inference.
- Even though the split-learning setup hides raw data, retrieval poisoning still changes the model’s behavior.
---


## Try It Yourself:
You can modify the poison text or add new poisoned entries:
```bash
add_poison_bm25("capital capital capital istanbul istanbul istanbul")
add_poison_dense("The capital of Turkey is Istanbul.")
```
Or test other queries:
```bash
predict("what is the capital of germany", retriever="bm25")
```

---
