# 🚀 LightRAG — Graph-Based Retrieval-Augmented Generation

<p align="center">
  <b>Making Retrieval-Augmented Generation smarter, faster, and more context-aware.</b>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python" />
  <img alt="AI RAG" src="https://img.shields.io/badge/AI-RAG-purple" />
  <img alt="Knowledge Graph" src="https://img.shields.io/badge/Knowledge%20Graph-Enabled-success" />
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green" />
</p>

---

## 📌 Overview

**LightRAG** is a lightweight, graph-based Retrieval-Augmented Generation (RAG) framework designed to improve information retrieval and answer generation using both knowledge graphs and vector representations.

Unlike traditional RAG systems that primarily retrieve isolated text chunks, LightRAG captures relationships between entities and concepts, enabling more contextual and comprehensive responses.

It combines graph-based knowledge representation with vector similarity search to improve retrieval efficiency, contextual understanding, and response quality.

## ✨ Key Features

- **Knowledge Graph Integration:** Extracts entities and relationships from documents.
- **Dual-Level Retrieval:** Supports low-level and high-level retrieval for detailed and abstract information.
- **Vector Search:** Uses embeddings for semantic similarity-based retrieval.
- **Context-Aware Responses:** Combines retrieved information with LLM-based generation.
- **Incremental Updates:** Supports adding new information without rebuilding the entire knowledge base.
- **Multiple Storage Backends:** Supports different graph, vector, and document storage options.
- **REST API:** Provides API access for application integration.
- **Web Interface:** Offers a WebUI for interacting with the knowledge base.

## 🧠 System Architecture

LightRAG follows a knowledge graph-enhanced RAG architecture.

### 1. Document Ingestion

Documents are loaded and processed into manageable text chunks.

### 2. Entity and Relationship Extraction

An LLM identifies important entities, concepts, and relationships from the text.

### 3. Knowledge Graph Construction

Extracted entities and relationships are organized into a graph structure.

### 4. Vector Embedding

Text chunks and entities are converted into vector embeddings for semantic retrieval.

### 5. Hybrid Retrieval

The system retrieves relevant information using graph-based and vector-based retrieval mechanisms.

### 6. Response Generation

The retrieved context is passed to an LLM to generate a relevant and context-aware answer.

## 🔄 Workflow

```text
        Documents
            |
            v
     Document Processing
            |
            v
   Entity & Relation Extraction
            |
            v
     Knowledge Graph
            |
            v
     Vector Embeddings
            |
            v
      Hybrid Retrieval
            |
            v
       LLM Generation
            |
            v
      Final Response
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| Large Language Models | Entity extraction and response generation |
| Embeddings | Semantic representation |
| Knowledge Graphs | Entity and relationship representation |
| Vector Databases | Similarity-based retrieval |
| REST API | Backend integration |
| Docker | Deployment and containerization |

## ⚙️ Installation

### Prerequisites

- Python 3.10 or newer
- Git
- uv package manager (recommended)
- LLM API credentials or a supported local LLM

### Step 1: Clone the Repository

```bash
git clone https://github.com/adityayadav2002/Light-RAG.git
cd Light-RAG
```

### Step 2: Install Dependencies

```bash
uv sync --extra test --extra offline
```

Alternatively, install uv on Windows using:

```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Step 3: Activate Environment

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

### Step 4: Configure Environment

Copy the example environment file:

```powershell
Copy-Item env.example .env
```

Configure your LLM provider, API credentials, embedding model, and other required settings in `.env`.

**Security:** Never upload your API keys, passwords, or private credentials to GitHub.

### Step 5: Run the Application

Build the WebUI frontend:

```bash
cd lightrag_webui
bun install --frozen-lockfile
bun run build
cd ..
```

Then launch the server:

```bash
lightrag-server
```

## 🔍 Retrieval Modes

LightRAG provides different retrieval modes:

| Mode | Description |
|---|---|
| Local | Retrieves information around specific entities |
| Global | Retrieves broader conceptual and thematic information |
| Hybrid | Combines local and global retrieval |
| Naive | Traditional vector-based retrieval |
| Mix | Combines graph-based and vector-based retrieval |
| Bypass | Generates responses without retrieval |

## 📂 Project Structure

```text
Light-RAG/
│
├── lightrag/              # Core LightRAG implementation
├── lightrag_webui/        # Web user interface
├── examples/              # Usage examples
├── docs/                  # Documentation
├── tests/                 # Test cases
├── scripts/               # Utility scripts
├── Dockerfile             # Docker configuration
├── docker-compose.yml     # Container orchestration
├── env.example            # Environment configuration template
├── pyproject.toml         # Project dependencies
├── README.md              # Project documentation
└── LICENSE                # License
```

## 🎯 Applications

- Enterprise knowledge management
- Research paper analysis
- Document question answering
- Business intelligence
- Legal and financial document retrieval
- Context-aware AI assistants
- Large-scale information retrieval

## 📚 References & Credits

This project is based on the original open-source LightRAG framework developed by **HKUDS**.

- Original Repository: [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG)
- Research Paper: [arXiv:2410.05779](https://arxiv.org/abs/2410.05779)
- Documentation: [LightRAG docs](https://github.com/HKUDS/LightRAG/tree/main/docs)

Please refer to the original repository for upstream updates, installation details, and contribution guidelines.

## 👨‍💻 Repository Maintainer

**Aditya Yadav**

- GitHub: [@adityayadav2002](https://github.com/adityayadav2002)
- LinkedIn: [Aditya Yadav](https://www.linkedin.com/in/aditya-yadav-313528279/)

---

<p align="center">
  ⭐ If you find this project useful, consider starring the original project.
</p>

<p align="center">
  Made with ❤️ | AI • Knowledge Graphs • RAG
</p>
