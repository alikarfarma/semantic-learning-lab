# Project Architecture

## 1. Purpose

This document describes the proposed architecture for NLP Foundations Lab. The project will be developed in two required phases:

1. A Word2Vec Skip-gram model for word embeddings, vector arithmetic, and nearest-neighbor search.
2. A small decoder-only Transformer for domain-specific question answering.

An optional third phase may add retrieval-augmented generation (RAG).

The architecture is designed to keep the phases understandable and independently evaluable. Domain, language, corpus, hardware, and deployment format are TBD.

## 2. System overview

```text
Approved source documents
           |
           v
  Data ingestion and preparation
           |
           +-----------------------------+
           |                             |
           v                             v
Phase 1 word-level pipeline       Phase 2 subword pipeline
           |                             |
           v                             v
Word2Vec Skip-gram                Decoder-only Transformer
           |                             |
           v                             v
Embedding artifact                Generated answers
           |
           v
Vector arithmetic and nearest-neighbor search

Optional Phase 3:
Approved documents -> chunking and indexing -> retrieval
                                             |
                                             v
                              Transformer receives evidence
```

## 3. Components and responsibilities

### 3.1 Source documents

Provide approved text material relevant to the project domain.

Responsibilities:

- Keep a record of each source, its version, language, and usage permissions.
- Preserve the original documents as read-only inputs.
- Exclude documents that are not approved for project use.

The domain, language, source formats, and corpus size are TBD.

### 3.2 Data ingestion and preparation

Convert approved documents into a consistent text representation for downstream use.

Responsibilities:

- Extract text from approved source formats.
- Normalize encoding and whitespace.
- Preserve document boundaries and source identifiers where practical.
- Identify extraction failures and duplicate or near-duplicate content.
- Produce data manifests and quality reports.
- Support reproducible train, validation, and test splits.

This component prepares text but does not define a single tokenizer for both model phases.

### 3.3 Phase 1 embedding pipeline

Train and use a Word2Vec Skip-gram model.

Responsibilities:

- Apply the Phase 1 word-level tokenization and vocabulary rules.
- Generate center-word and context-word training examples.
- Train the Skip-gram model.
- Save the learned vectors, vocabulary, and training configuration.
- Provide vector lookup, vector arithmetic, and nearest-neighbor search.

Example query:

```text
king - man + woman
```

The system calculates a query vector and ranks vocabulary items by similarity. Results are approximate and depend on the training corpus; a specific analogy result is not guaranteed.

### 3.4 Phase 2 language-model pipeline

Train and use a small decoder-only Transformer.

Responsibilities:

- Train a separate subword tokenizer on the approved training split.
- Convert text into sequences for causal next-token prediction.
- Train and save the Transformer model and tokenizer.
- Format questions using a versioned prompt template.
- Generate bounded answers during inference.
- Evaluate answer quality on held-out questions.

The model should be evaluated for factual correctness, relevance, unsupported claims, and behavior when the answer is not available in its training or supplied context.

### 3.5 Evaluation

Evaluate each phase separately using data not used to train its model.

Phase 1 evaluation includes:

- Nearest-neighbor relevance.
- Analogy-style vector arithmetic.
- Vocabulary coverage and out-of-vocabulary behavior.
- Robustness to empty or malformed queries.

Phase 2 evaluation includes:

- Held-out language-modeling measurements.
- Question-answer correctness and relevance.
- Handling of unanswerable and out-of-domain questions.
- Reproducibility and inference resource use.

Evaluation datasets, scoring rubrics, and numeric acceptance thresholds are TBD.

### 3.6 Optional Phase 3 retrieval

Add document retrieval to provide the language model with relevant source passages at inference time.

Responsibilities:

- Split approved documents into traceable chunks.
- Build and update a search index.
- Retrieve relevant passages for a question.
- Pass retrieved evidence to the language model.
- Return source identifiers or citations where supported.
- Evaluate whether retrieval improves answer grounding.

Phase 3 is optional and depends on the Phase 2 evaluation and project needs.

## 4. Data flow and phase boundaries

The two required phases share:

- Approved source documents.
- Data provenance and permissions rules.
- Text extraction and common normalization where appropriate.
- Reproducibility and dataset-splitting practices.

The phases keep separate:

- Tokenization and vocabulary.
- Training examples and model objectives.
- Model artifacts and inference interfaces.
- Evaluation methods and reports.

Phase 1 operates on word-level tokens and learns word vectors. Phase 2 operates on subword tokens and learns to predict the next token. The Phase 1 embedding artifact is not automatically used as the Transformer's token embedding table.

## 5. Proposed component interfaces

These are proposed contracts. Exact formats and schemas are TBD.

| Interface | Input | Output |
|---|---|---|
| Prepared text dataset | Approved source documents and preprocessing configuration | Normalized text, document identifiers, split manifest, and quality report |
| Phase 1 training | Training text and embedding configuration | Embedding vectors, vocabulary, and run metadata |
| Phase 1 query | Words or weighted word expression | Ranked nearest words with similarity scores, or a clear out-of-vocabulary result |
| Phase 2 training | Training text, tokenizer, and model configuration | Model checkpoint, tokenizer files, and run metadata |
| Phase 2 inference | Question, prompt configuration, model, and tokenizer | Bounded generated answer |
| Phase 3 retrieval (optional) | Question and indexed approved documents | Ranked evidence passages with source identifiers |

## 6. Proposed repository organization

The final structure will be agreed in Phase 0 before implementation. This is a starting proposal:

```text
docs/
  architecture.md
  interfaces.md
  decisions/

configs/
  data/
  embeddings/
  language_model/

data/
  README.md

src/
  nlp_project/
    data/
    embeddings/
    language_model/
    evaluation/
    retrieval/          # Optional Phase 3

scripts/
tests/
  unit/
  integration/
```

Raw datasets, trained model artifacts, and secrets should not be committed to Git by default. Their storage and access policy are TBD.

## 7. Cross-cutting requirements

- Keep data provenance and usage permissions traceable.
- Record configuration, random seed, code revision, and data version for each training run.
- Prevent evaluation data from leaking into training.
- Keep model artifacts separate from source code.
- Document known limitations and failed experiments.
- Do not set performance targets until the domain, corpus, and intended use are defined.

## 8. Open decisions

The following decisions remain TBD:

- Project domain and supported language or languages.
- Approved source documents, source formats, and usage permissions.
- Corpus size and data-splitting proportions.
- Hardware and resource limits.
- Training framework and packaging approach.
- Inference interface and deployment environment.
- Evaluation dataset, review process, and acceptance criteria.
- Storage location and access policy for datasets and model artifacts.
- Whether Phase 3 RAG is needed.

## 9. Architecture milestone

This architecture is ready for review when:

- Every component has a clear responsibility.
- The Phase 1 and Phase 2 data flows are documented separately.
- Shared services and phase-specific components are identified.
- Proposed interfaces are understood.
- Unknown project details are listed as open decisions rather than assumed.
