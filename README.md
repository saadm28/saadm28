## Hi, I'm Saad 👋

**AI Engineer in London.** I build LLM agents, RAG pipelines and the evaluation around them, and take them from a vague problem to a system running in production.

I've shipped AI across healthcare, legal, fintech and e-commerce. The part I care most about is what makes it trustworthy: evals, grounding, guardrails, and knowing when *not* to use an LLM.

### Featured projects

**[rag-eval-lab](https://github.com/saadm28/rag-eval-lab)**: which PDF parsing, chunking and embedding choices actually find the right page in bank 10-K filings? It's a controlled study over 2,942 pages and 309 questions, with confidence intervals and multiple-comparison correction, and it runs locally for $0. The main finding: the embedding model moved quality the most, while a parser 5× slower was not detectably better.

**[crc-msi-classification](https://github.com/saadm28/crc-msi-classification)**: predicting microsatellite instability (MSI) in colorectal cancer from tissue slides and clinical data. It uses CNN transfer learning on 193k TCGA pathology images plus a hybrid patient-level model. It caught every MSI case among held-out patients, and its top clinical features match known MSI biology. This was my MSc research at the University of Sheffield.

### What I build

- **Agents**: LangGraph workflows with tool use, human-in-the-loop approval gates and traceable runs
- **RAG over messy documents**: ingestion (including scanned PDFs and OCR), retrieval and grounded Q&A
- **Document automation**: turning PDFs and spreadsheets into structured data, reports and slide decks
- **Applied deep learning**: hybrid image + metadata models for colorectal cancer subtype classification

### Stack

**AI**: LangGraph · LangChain · OpenAI & Anthropic APIs · RAG · evals<br>
**ML**: PyTorch · TensorFlow · Transformers · computer vision<br>
**Data**: Python · SQL · PostgreSQL · pgvector · FAISS · Pinecone<br>
**Infra**: FastAPI · Docker · AWS (Lambda, S3, RDS, EC2) · CI/CD

### Get in touch

[LinkedIn](https://www.linkedin.com/in/saad-muhammad/) · saadmuhammad451@gmail.com
