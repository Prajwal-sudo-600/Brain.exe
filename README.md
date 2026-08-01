# 🧠 Brain.exe

> **Because understanding someone else's code shouldn't require telepathy.**

Brain.exe is an AI-powered software architecture assistant that analyzes entire codebases and helps developers understand how they work.

Instead of simply answering questions with an LLM, Brain.exe builds a structured understanding of a repository by analyzing its architecture, dependencies, source code, and relationships between components. This allows developers to explore unfamiliar projects, identify architectural issues, understand code flow, and make informed engineering decisions.

---

## ✨ Vision

Modern software projects grow faster than developers can understand them.

Reading hundreds of files just to answer simple questions like:

* *Where does authentication happen?*
* *What breaks if I remove this module?*
* *Which services depend on the database?*
* *Why is this package so tightly coupled?*

shouldn't take hours.

Brain.exe aims to become an intelligent engineering assistant that **understands software before explaining it.**

---

## 🚀 Features

### Repository Analysis

* Analyze local or GitHub repositories
* Extract project structure
* Detect modules and packages
* Understand file relationships

### Code Intelligence

* Parse classes, functions, methods, and imports
* Build dependency graphs
* Track call relationships
* Identify architectural boundaries

### AI-Powered Insights

* Explain project architecture
* Answer questions about the codebase
* Summarize modules
* Suggest refactoring opportunities
* Detect potential architectural smells

### Developer Tools

* Semantic code search
* Documentation generation
* Dead code detection
* Circular dependency detection
* Complexity analysis

---

## 🏗️ Planned Architecture

```text
           GitHub Repository
                    │
                    ▼
            Repository Parser
                    │
                    ▼
          Abstract Syntax Tree (AST)
                    │
                    ▼
        Dependency & Relationship Graph
                    │
      ┌─────────────┴─────────────┐
      ▼                           ▼
 PostgreSQL                 Vector Database
      │                           │
      └─────────────┬─────────────┘
                    ▼
             AI Reasoning Engine
                    │
                    ▼
               FastAPI Backend
                    │
                    ▼
            Web Dashboard / API
```

---

## 🛠️ Tech Stack

### Backend

* Python
* FastAPI
* SQLAlchemy
* PostgreSQL

### AI & Machine Learning

* Python AST
* Embeddings
* Vector Search
* Large Language Models

### Infrastructure

* Docker
* GitPython
* Alembic
* Pytest

---

## 🎯 Project Goals

Brain.exe is **not** another AI chatbot.

The goal is to build a system that genuinely understands software architecture before generating answers.

Long-term goals include:

* Repository understanding
* Architecture visualization
* Semantic search
* Dependency analysis
* Maintainability scoring
* Technical debt detection
* Intelligent code explanations
* Engineering recommendations

---

## 📌 Roadmap

### Phase 1

1. Repository ingestion
2. Python AST parsing
3. File metadata extraction

### Phase 2

1. Dependency graph generation
2. Database integration
3. Repository visualization

### Phase 3

1. Semantic search
2. Embedding generation
3. Natural language querying

### Phase 4

1. AI architecture assistant
2. Code smell detection
3. Refactoring recommendations
4. Documentation generation

---

## 💡 Why Brain.exe?

Software doesn't become difficult because it's large.

It becomes difficult because **knowledge is scattered across thousands of files.**

Brain.exe exists to transform repositories into knowledge that developers can explore, understand, and trust.

---

## ⚠️ Status

> 🚧 **Currently under active development.**

Brain.exe is being built incrementally, with a focus on clean architecture, scalable backend design, and practical AI integration.

---

