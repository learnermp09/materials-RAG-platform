# Materials Intelligence Search

## Overview

Materials Intelligence Search is an end-to-end Information Retrieval (IR) and Retrieval-Augmented Generation (RAG) platform designed for materials science, chemical engineering, and packaging research. The project leverages the OpenAlex scholarly database as its primary data source and Elasticsearch as the search engine to build a scalable scientific literature search system.

The objective is to demonstrate how modern AI-powered knowledge retrieval systems are designed and deployed in industrial research and development environments. The platform enables users to efficiently search, filter, and retrieve scientific publications related to polymers, packaging materials, coatings, composites, biomaterials, and other advanced materials.

In later phases, the project will evolve into a production-ready RAG application by integrating vector embeddings, hybrid search, FastAPI, Streamlit, and Large Language Models (LLMs) to provide context-aware answers grounded in scientific literature.

This repository emphasizes industry-standard software engineering practices, including modular architecture, clean code, configuration management, testing, containerization, and API-driven deployment.

## Project Objectives

* Build a scalable scientific literature search engine using Elasticsearch.
* Retrieve and index materials science publications from OpenAlex.
* Design optimized Elasticsearch mappings for efficient retrieval.
* Implement advanced search capabilities such as full-text search, phrase search, fuzzy matching, filtering, highlighting, and aggregations.
* Develop a modular Retrieval-Augmented Generation (RAG) pipeline.
* Expose the retrieval engine through a FastAPI backend.
* Build an interactive Streamlit interface for researchers and engineers.
* Deploy the complete system using Docker and cloud-native best practices.

## Target Users

* Materials Scientists
* Chemical Engineers
* Packaging Engineers
* Polymer Researchers
* R&D Professionals
* AI and Data Engineers
* Students and Researchers in Materials Informatics

## Technology Stack

* Python
* Elasticsearch
* OpenAlex API
* FastAPI
* Streamlit
* Docker
* Large Language Models (OpenAI/Groq/Ollama)
* GitHub Actions (CI/CD)
* Pytest

## Long-Term Roadmap

Phase 1 – Scientific Literature Retrieval with Elasticsearch

Phase 2 – Advanced Search and Query Optimization

Phase 3 – Hybrid Search (BM25 + Vector Search)

Phase 4 – Retrieval-Augmented Generation (RAG)

Phase 5 – FastAPI Backend

Phase 6 – Streamlit Frontend

Phase 7 – Dockerized Deployment and Cloud Hosting

