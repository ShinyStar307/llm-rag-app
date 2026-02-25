# LLM-App (Pathway)

LLM-App is a collection of production-ready templates and cookbooks for building responsive LLM applications on top of [Pathway](https://github.com/pathwaycom/pathway). The templates focus on real-time data ingestion, continuously updated vector indexes, and configurable RAG pipelines defined in YAML.

## What’s in this repo

- **Templates**: End-to-end apps with Docker files, YAML configs, and optional UIs.
- **Cookbooks**: Notebooks that walk through advanced workflows and agentic patterns.
- **Assets**: Logos and diagrams used across templates.

## Highlights

- Real-time document indexing (local folders, Google Drive, SharePoint)
- RAG and summarization endpoints with Pathway servers
- Adaptive retrieval strategies to control context size and cost
- Multimodal parsing for PDFs, images, and slide decks
- MCP server template for standardized tool access
- Alerting and SQL generation pipelines

## Quickstart

Pick a template, follow its README, and run locally or with Docker. As a minimal example:

1) Open [templates/question_answering_rag/README.md](templates/question_answering_rag/README.md)
2) Set the required environment variables (usually `OPENAI_API_KEY`)
3) Run either:
	- `python app.py` (local)
	- `docker compose up --build` (Docker)

Each template is self-contained and documents its own configuration in an `app.yaml` file.

## Templates catalog

- [templates/adaptive_rag](templates/adaptive_rag/README.md) – Adaptive RAG with geometric retrieval strategy.
- [templates/document_indexing](templates/document_indexing/README.md) – Real-time vector store with retrieval endpoints.
- [templates/document_store_mcp_server](templates/document_store_mcp_server/README.md) – MCP server exposing document store tools.
- [templates/drive_alert](templates/drive_alert/README.md) – Google Drive monitoring with Slack alerts on answer changes.
- [templates/multimodal_rag](templates/multimodal_rag/README.md) – Multimodal RAG using GPT-4o for tables and images.
- [templates/private_rag](templates/private_rag/README.md) – Fully local RAG with Ollama/Mistral.
- [templates/question_answering_rag](templates/question_answering_rag/README.md) – Full RAG app with retrieval + Q&A + summaries.
- [templates/slides_ai_search](templates/slides_ai_search/README.md) – Search across slides/PDFs with a UI.
- [templates/unstructured_to_sql_on_the_fly](templates/unstructured_to_sql_on_the_fly/README.md) – Parse PDFs into PostgreSQL and generate SQL from questions.

## Cookbooks

See [cookbooks](cookbooks) for Jupyter notebooks and guided experiments (e.g., agentic RAG patterns).

## Requirements

- Python >= 3.10
- Pathway (declared in [pyproject.toml](pyproject.toml))

Individual templates may require extra dependencies and API keys; check each template README for details.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) and follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## License

MIT. See [LICENSE](LICENSE).
