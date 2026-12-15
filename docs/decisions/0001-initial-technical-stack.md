\# ADR 0001: Initial Technical Stack



\- Status: Approved

\- Date: 2026-12-14

\- Decision owners: Ali Karfarma



\## Context



The project needs a small, reproducible implementation for two learning phases: Word2Vec Skip-gram embeddings and a decoder-only Transformer. The domain, corpus, language, and available hardware have not yet been selected.



\## Proposed decisions



| Area | Initial choice | Status |

|---|---|---|

| Programming language | Python | Accepted |

| Transformer framework | PyTorch | Accepted |

| Phase 1 embedding objective | Word2Vec Skip-gram with negative sampling | Accepted |

| Configuration files | YAML under `configs/` | Accepted |

| Project metadata and dependencies | `pyproject.toml` | Accepted |

| Training-run metadata | Record configuration, random seed, data version, code revision, and metrics | Accepted |

| Raw data and model artifacts | Keep outside Git by default | Accepted |



These choices establish a starting point. They do not set a model size, corpus size, performance target, or hardware requirement.



\## Consequences



\- The implementation can share Python utilities while keeping Phase 1 and Phase 2 model pipelines separate.

\- Training runs should be reproducible from recorded configuration and data references.

\- Raw documents and large checkpoints will not inflate the Git repository.

\- Dependency management and supported Python versions still need to be finalized before implementation.

