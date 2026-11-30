# NutriChat — Local RAG for Nutrition Knowledge

A local Retrieval-Augmented Generation (RAG) project that explores how to build a document-grounded question-answering system using Python, PyTorch, Hugging Face models, and vector similarity search.

The system uses the open textbook *Human Nutrition: 2020 Edition* as its knowledge source. It demonstrates the core RAG workflow: PDF ingestion, sentence-based chunking, dense embeddings, semantic retrieval, prompt construction, and local language-model generation.

> **Project status:** Learning and engineering prototype. The primary implementation is maintained in the Jupyter notebook under `notebooks/`. The repository is being developed toward a modular, tested application.

---

## Objectives

- Build a RAG pipeline while understanding each component rather than relying on a high-level orchestration framework.
- Explore document parsing, chunking strategies, and information preservation.
- Generate dense vector embeddings using a pretrained sentence-transformer.
- Implement semantic retrieval using vector similarity and PyTorch.
- Ground language-model responses in retrieved textbook passages.
- Preserve source-page information to support evidence inspection.
- Establish a foundation for evaluation, optimization, and future application development.

## Architecture

The pipeline is divided into an indexing stage and a query stage.

### 1. Document ingestion

The PDF is processed with PyMuPDF (`fitz`).

The ingestion stage extracts page text, normalizes whitespace, tracks page information, and collects basic document statistics such as character, word, sentence, and token counts.

### 2. Sentence-based chunking

The extracted text is segmented into sentences using spaCy's English sentencizer.

Sentences are grouped into chunks, with the current notebook configuration using a target of 10 sentences per chunk. Low-information chunks are filtered using a token-count threshold.

Chunking is a retrieval design decision: chunks must retain enough context to represent a useful passage while remaining focused enough to retrieve accurately.

### 3. Dense embeddings

Text chunks are encoded using the pretrained model:

`sentence-transformers/all-mpnet-base-v2`

The model produces 768-dimensional dense vectors. Each vector represents a chunk in a learned semantic space, allowing passages to be retrieved based on meaning rather than exact keyword overlap.

Embeddings are generated in batches to improve processing efficiency.

### 4. Semantic retrieval

At query time, the question is encoded using the same embedding model.

The query vector is compared with the stored document vectors using dot-product similarity. The highest-ranked passages are selected using top-k retrieval.

Retrieved passages retain source-page information so that the underlying textbook content can be inspected.

### 5. Prompt construction and generation

The retrieved passages are formatted into a prompt alongside the user's question.

The notebook uses Hugging Face tokenizers and model chat templates where supported, and generates responses with a local causal language model.

The intended behavior is to answer using retrieved evidence and avoid unsupported claims when the supplied context is insufficient.

---

## Technology Stack

| Component | Technology |
|---|---|
| Language | Python |
| Deep learning | PyTorch |
| PDF parsing | PyMuPDF |
| Sentence segmentation | spaCy |
| Embedding model | Sentence Transformers |
| Model ecosystem | Hugging Face Transformers |
| Similarity computation | PyTorch tensors |
| Notebook environment | Jupyter |
| Testing | pytest |

This project intentionally explores the underlying retrieval operations instead of using a high-level RAG orchestration framework.

## Repository Structure

```text
nutrichat-local-rag/
├── notebooks/
│   └── Local_LLM.ipynb
├── data/
│   ├── raw/
│   │   └── .gitkeep
│   └── processed/
│       └── .gitkeep
├── tests/
├── .gitignore
├── requirements.txt
└── README.md
```

### Directory purpose

- `notebooks/` — Main implementation, experiments, and demonstrations.
- `data/raw/` — Original local documents. Large or copyrighted source files are not committed by default.
- `data/processed/` — Extracted text, chunks, embeddings, and other generated artifacts. These are excluded from Git.
- `tests/` — Automated tests to be added as the pipeline is modularized.

The notebook is the current source of implementation. Python modules can be extracted into a `src/` package as the pipeline becomes stable and independently testable.

---

## Getting Started

### Prerequisites

- Python 3.10 or newer
- Git
- VS Code with the Python and Jupyter extensions
- A CPU or compatible NVIDIA GPU
- Sufficient disk space for downloaded model weights

A GPU is recommended for faster local model inference and embedding generation, but the pipeline can also run on CPU with reduced performance.

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd nutrichat-local-rag
```

### 2. Create a virtual environment

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, you can use the environment's Python executable directly or configure your local PowerShell execution policy appropriately.

### 3. Install dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

PyTorch installation can vary depending on your operating system and CUDA version. If you want GPU acceleration, install the appropriate PyTorch build from the official PyTorch installation instructions.

### 4. Add the source textbook

Place the PDF in:

```text
data/raw/
```

The source PDF is not included in the repository. Use a legally obtained copy of the textbook.

### 5. Open and run the notebook

Open:

```text
notebooks/Local_LLM.ipynb
```

Select the Python interpreter from your project environment and execute the notebook cells in order.

The first run may download pretrained embedding and language-model weights from Hugging Face. Model download size, memory requirements, and inference speed depend on the selected language model.

---

## Important Configuration

The current embedding configuration uses:

```text
sentence-transformers/all-mpnet-base-v2
```

The model produces 768-dimensional embeddings.

The notebook currently uses:

- Sentence-based chunks
- 10 sentences per chunk
- A minimum chunk length filter
- Batched embedding generation
- Dot-product similarity
- Top-k passage retrieval

These values are initial experimental settings, not universally optimal parameters. Chunk size, filtering thresholds, similarity metrics, and retrieval depth should be evaluated against a representative question set.

## Evaluation and Limitations

This is a prototype intended to demonstrate and investigate the core RAG pipeline.

Potential limitations include:

- PDF extraction may lose table structure, reading order, or formatting.
- Sentence grouping can split concepts across chunk boundaries.
- Dense retrieval may miss exact identifiers, numbers, or rare terminology.
- Similarity scores are not probabilities of factual correctness.
- A language model may generate unsupported statements even when context is provided.
- Local model quality and latency depend on the selected model and available hardware.
- Retrieval quality has not yet been established through a comprehensive benchmark.

Future evaluation should measure retrieval recall at k, ranking quality, answer correctness, faithfulness to retrieved evidence, latency, and memory usage.

## Roadmap

- [ ] Validate PDF extraction quality and page references.
- [ ] Compare sentence-based and token-based chunking.
- [ ] Evaluate chunk size and overlap on a fixed question set.
- [ ] Measure retrieval Recall@k and ranking quality.
- [ ] Add answer-grounding and refusal tests.
- [ ] Add automated unit tests for ingestion, chunking, and retrieval.
- [ ] Extract stable notebook components into a modular Python package.
- [ ] Add a reproducible command-line or API interface.
- [ ] Document model hardware requirements and benchmark results.

## Learning Focus

The project is designed to build practical understanding of:

- Document processing and text normalization
- Sentence segmentation and chunking
- Tokenization and embedding representations
- Dense vector search and cosine/dot-product similarity
- Top-k retrieval and ranking
- Prompt augmentation and context grounding
- Local inference with Hugging Face Transformers
- Evaluation and debugging of retrieval systems

## Acknowledgements

- Hugging Face — pretrained models and Transformers ecosystem
- Sentence Transformers — sentence embedding models
- PyTorch — tensor operations and deep learning
- PyMuPDF — PDF processing
- spaCy — sentence segmentation

## Disclaimer

NutriChat is an educational and experimental project. It is not a medical diagnostic tool and should not be used as a substitute for professional medical or nutrition advice. Generated responses may be incomplete or incorrect; verify important information against the original source.
