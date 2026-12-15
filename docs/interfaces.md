# Component Interfaces

## 1. Purpose

This document defines the initial data and software contracts between the components of NLP Foundations Lab. The interfaces are intentionally small so Phase 1 and Phase 2 can evolve independently. Exact serialization formats and schemas may be refined before implementation.

## 2. Interface principles

- Pass explicit configuration rather than relying on hidden defaults.
- Record data version, code revision, and configuration with every training run.
- Keep raw source documents separate from derived datasets and model artifacts.
- Make errors explicit, especially for invalid inputs, missing artifacts, and out-of-vocabulary terms.
- Keep Phase 1 word tokenization separate from Phase 2 subword tokenization.
- Do not treat model output as verified fact; evaluation and optional retrieval provide separate evidence.

## 3. Shared data interfaces

### 3.1 Source manifest

The source manifest describes approved input documents without requiring raw documents to be committed to Git.

| Field | Description | Status |
|---|---|---|
| `document_id` | Stable identifier for a source document | Required |
| `path_or_uri` | Location of the source document | Required; access policy TBD |
| `source_name` | Human-readable source name | Required |
| `language` | Language or languages in the document | Required; project languages TBD |
| `version_or_date` | Source version or acquisition date | Required where known |
| `permission_status` | Whether use is approved and any restrictions | Required |
| `checksum` | Optional content hash for change detection | Recommended |

### 3.2 Prepared text record

A prepared text record is the shared, normalized text input available to downstream phases. It is not a shared tokenization format.

| Field | Description |
|---|---|
| `document_id` | Source manifest identifier |
| `text` | Extracted and normalized text |
| `language` | Language identifier, if known |
| `split` | `train`, `validation`, or `test` assignment |
| `preprocessing_version` | Version or identifier for normalization rules |
| `source_location` | Optional page, section, or offset reference |

Prepared text must retain document-level split assignments to help prevent leakage between training and evaluation.

## 4. Phase 1 interfaces

### 4.1 Embedding training input

- Prepared text records assigned to the training split.
- Phase 1 tokenization and vocabulary configuration.
- Skip-gram training configuration, including context window, vector size, and training settings.
- Reproducibility metadata such as random seed and code revision.

### 4.2 Embedding training output

The Phase 1 training process produces:

- A word-to-vector artifact.
- A vocabulary mapping tokens to stable IDs.
- Training configuration and run metadata.
- Training diagnostics and evaluation results in a separate report.

### 4.3 Vector query request

A query may contain one or more weighted terms. Example:

```text
king - man + woman
```

The query interface accepts:

- Terms present in the trained vocabulary.
- Optional numeric weights; omitted weights default to `+1` for included terms and `-1` for subtracted terms.
- A requested number of nearest neighbors (`top_k`), with a documented default.
- Optional terms to exclude from returned results, including query terms by default.

### 4.4 Vector query response

Return a ranked list containing:

- `token`: candidate vocabulary item.
- `score`: cosine similarity to the query vector.
- `rank`: one-based result position.

If any query term is out of vocabulary, return a clear error or structured warning identifying the missing term. Do not silently ignore it.

## 5. Phase 2 interfaces

### 5.1 Tokenizer training input and output

Input:

- Training-split prepared text only.
- Tokenizer configuration and any required special tokens.
- Reproducibility metadata.

Output:

- Tokenizer model and vocabulary files.
- Tokenizer configuration.
- A report of representative tokenizations and vocabulary coverage.

The tokenizer is trained independently of the Phase 1 word vocabulary.

### 5.2 Language-model training input

- Training-split token sequences produced by the Phase 2 tokenizer.
- Model and optimizer configuration.
- Validation data used for model selection, not gradient updates.
- Reproducibility metadata.

### 5.3 Language-model training output

- Model checkpoint and model configuration.
- Tokenizer artifact reference.
- Training logs and selected checkpoint metadata.
- Evaluation report stored separately from the checkpoint.

### 5.4 Question-answer inference request

The initial inference interface accepts:

- `question`: required user question.
- `max_new_tokens`: output length limit.
- Optional decoding settings, such as greedy decoding or sampling parameters.
- Optional context, reserved for a future retrieval interface.

Prompt formatting is handled by a versioned template and is not embedded in the question text contract.

### 5.5 Question-answer inference response

Return:

- `answer`: generated response text.
- `model_id`: checkpoint or model version used.
- `prompt_version`: prompt template version used.
- `finish_reason`: for example, length limit reached or stop condition met.

Source citations are not guaranteed in Phase 2 unless a grounding mechanism is implemented.

## 6. Optional Phase 3 retrieval interfaces

### 6.1 Retrieval request

- User question.
- Requested number of passages (`top_k`).
- Optional metadata filters, such as source or language.

### 6.2 Retrieved passage response

Each passage includes:

- `passage_id`: stable chunk identifier.
- `document_id`: source manifest identifier.
- `text`: retrieved passage text.
- `score`: retrieval relevance score.
- `source_location`: page, section, or offset when available.

### 6.3 Grounded generation request

The generation component receives the user question plus a bounded set of retrieved passages. It must retain passage identifiers so the answer can refer to evidence. Behavior for insufficient or conflicting evidence must be defined and evaluated before Phase 3 acceptance.

## 7. Error behavior

Components should return actionable errors for at least these cases:

- Missing or unreadable input document.
- Unsupported file format or failed text extraction.
- Invalid or empty training dataset.
- Unknown token in a Phase 1 vector query.
- Missing or incompatible tokenizer/model artifacts.
- Input question exceeding supported context length.
- Invalid configuration values.

Error messages should identify the failing operation and relevant input or configuration without exposing secrets or sensitive document contents.

## 8. Compatibility and versioning

- Version data schemas when their fields or meaning change incompatibly.
- Store the schema/configuration version with generated datasets and model artifacts.
- Document migration steps for incompatible changes.
- Keep Phase 1 and Phase 2 artifacts distinguishable by phase and version.

## 9. Decisions still open

The following interface details remain TBD until project constraints are known:

- Serialization format for manifests and records.
- Supported document formats and language identifiers.
- Exact tokenizer and model artifact formats.
- CLI, Python API, or other inference interface.
- Logging, privacy, and retention rules.
- Phase 3 retrieval scoring, context budget, and citation format.
