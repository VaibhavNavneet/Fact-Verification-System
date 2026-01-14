# 📚 Long-Form Fact Verification & Contradiction Detection System

This project implements a **retrieval-augmented fact-verification system for long novels/books**, designed to automatically **retrieve evidence passages** and determine whether a given claim is **entailed, contradicted, or neutral** with respect to the text.

Unlike generative RAG systems, this pipeline frames the problem as a **semantic retrieval + Natural Language Inference (NLI)** task, enabling explicit contradiction detection and measurable evaluation.

---

## 🚀 What This System Does

Given:
- a **long book/novel**
- and a **hypothesis / claim**

the system:

1. Semantically retrieves the **most relevant passages**
2. Runs **NLI reasoning** between each passage and the claim
3. Aggregates multi-evidence signals
4. Outputs a final judgment:
   - ✅ Entails  
   - ❌ Contradicts  
   - ⚪ Neutral  

---

## 🧠 Core Architecture

Book → Chunking → Embeddings → Vector Search → Evidence Retrieval
↓
NLI Classification
↓
Multi-Evidence Scoring
↓
Final Fact Verification


---

## 🧩 Pipeline Breakdown

### 1. Document Processing
- Long novels are split into **paragraph-level text chunks**
- Each chunk is embedded using **SentenceTransformers**
- Embeddings are cached in memory for fast similarity search

### 2. Evidence Retrieval
- Hypotheses are embedded into the same vector space
- **Cosine similarity** is used to retrieve the **top-k most relevant chunks**
- This acts as a lightweight **vector database**

### 3. Natural Language Inference (Core Reasoning)
- Each retrieved passage is paired with the hypothesis
- A **RoBERTa-large-MNLI** model predicts:
  - Entailment
  - Contradiction
  - Neutral
- Softmax probabilities are stored for downstream reasoning

### 4. Reranking & Contradiction Focus
- Retrieved passages are **reranked based on contradiction confidence**
- The system tracks:
  - strongest contradiction
  - number of contradictions
  - label distributions

### 5. Decision Layer
A custom aggregation layer combines:
- maximum contradiction probability  
- contradiction ratios  
- evidence counts  

to generate a **final verification decision**.

### 6. Evaluation
The notebook includes full evaluation using:
- accuracy  
- contradiction recall  
- confusion matrix  
- classification reports  

Thresholds are tuned empirically using dataset statistics.

---

## 🛠 Technologies Used

- Python  
- PyTorch  
- HuggingFace Transformers  
- SentenceTransformers  
- NumPy  
- RoBERTa-large-MNLI  

---

## 📊 Key Capabilities

- Handles **long-form documents (1,000+ chunks per book)**
- Performs **multi-passage reasoning**
- Supports **contradiction-focused reranking**
- Provides **quantitative evaluation**, not just demos
- Avoids hallucination by using **explicit NLI inference**

---

## ⚠️ Current Limitations

This is a **prototype research system**, not a production engine.

- In-memory vector store (no FAISS/Chroma yet)
- Heuristic decision layer (no trained meta-classifier)
- No structured knowledge representation
- Compute-heavy for very large corpora
- No entity, event, or timeline modeling

---

## 🔮 Planned Extensions

- Knowledge graph extraction (entities, relations, events)
- FAISS / Pathway based streaming vector store
- Learned decision model instead of thresholds
- Cross-book consistency verification
- Event-level contradiction detection

---

## 📂 Project Structure

main.ipynb # End-to-end pipeline and evaluation notebook
README.md # Project documentation
report # report for the desired project

---

## 🏁 Final Note

This project demonstrates how **long-form factual verification** can be reframed as a **retrieval + NLI reasoning problem**, enabling explainable contradiction detection and measurable system performance.
