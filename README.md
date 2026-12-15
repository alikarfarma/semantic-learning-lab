\# NLP Foundations Lab



An educational NLP project exploring semantic word embeddings and small language models.



\## Project phases



\### Phase 1: Semantic embeddings



Train a Word2Vec Skip-gram model on approved text documents. Use its word vectors for semantic similarity, vector arithmetic, and nearest-neighbor search.



\### Phase 2: Domain-specific question answering



Train a small decoder-only Transformer to answer simple questions about an agreed domain.



\### Optional Phase 3: Retrieval-augmented generation



Explore retrieving relevant passages from approved documents to provide evidence for generated answers.



\## Project status



The project is in Phase 0: repository structure and architecture planning.



Domain, language, corpus, hardware, schedule, and performance targets are TBD.



\## Repository guide



\- `docs/` — architecture, interfaces, and technical decisions

\- `configs/` — configuration files

\- `data/` — data guidance; raw and generated datasets are excluded from Git

\- `src/nlp\_project/` — project implementation

\- `tests/` — automated checks

\- `.github/workflows/` — GitHub Actions workflows



See \[`docs/architecture.md`](docs/architecture.md) for the proposed system design.



\## Data and model artifacts



Do not commit raw datasets, secrets, or trained model checkpoints. Follow the project’s data permissions and storage decisions before adding any training data.



\## Development setup



Development setup instructions will be added when the initial implementation stack and environment are finalized.



\## License



License: TBD.

