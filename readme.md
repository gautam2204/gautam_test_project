### LLM Testing
This project demonstrates the use of Retrieval-Augmented Generation (RAG) applications with local and remote Large Language Models (LLMs), vector stores, and evaluation frameworks. It is organized into multiple sections, each focusing on different aspects of RAG, MCP (Model Context Protocol), and LLM evaluation.

Project Structure
.env
Stores environment variables, including API keys.

.gitignore
Git ignore rules for Python, Jupyter, VS Code, and test output.

.deepeval
Configuration and cache files for the DeepEval evaluation framework.

create_local_rag
Contains the main notebook for building a local RAG application and related resources.

local_rag_application.ipynb
Jupyter notebook for creating a local RAG pipeline using LangChain, ChromaDB, and HuggingFace embeddings.
mcp_doc.txt
Documentation and context data about Model Context Protocol (MCP).
local_rag_store/
Directory for persisted vector store (ChromaDB) and its database files.
section_1
Introductory setup and evaluation using DeepEval and local LLMs.

Section_2_usingLocalLLMWithActualDataUsingLangChain
Demonstrates using LangChain with local LLMs and actual data, including installation and evaluation steps.

Section3_TestingRAGApplication
Contains a notebook for testing the RAG application and evaluating its performance.

Key Components
RAG Application
Loads context data from mcp_doc.txt.
Splits documents into chunks using LangChain's text splitters.
Embeds chunks using HuggingFace models.
Stores embeddings in ChromaDB (chroma.sqlite3).
Retrieves relevant context for user queries and generates answers using a local LLM (Ollama).
Model Context Protocol (MCP)
MCP is a protocol for exchanging context between AI applications and external services.
Supports lifecycle management, capability negotiation, and core primitives (tools, resources, prompts).
See mcp_doc.txt for detailed documentation.
Evaluation
Uses DeepEval for automated evaluation of LLM outputs.
Supports metrics like answer relevancy and bias.
Configuration files for DeepEval are stored in .deepeval and section-specific .deepeval directories.
Setup Instructions
Install dependencies
Run the following commands in your terminal:

Configure environment

Add your Confident AI API key to .env:
Run notebooks

Start with create_local_rag/local_rag_application.ipynb to build and persist your local RAG store.
Explore Section_2_usingLocalLLMWithActualDataUsingLangChain/setup.ipynb and Section3_TestingRAGApplication/TestingRAG.ipynb for evaluation and testing.
References
create_local_rag/local_rag_application.ipynb
create_local_rag/mcp_doc.txt
Section_2_usingLocalLLMWithActualDataUsingLangChain/setup.ipynb
Section3_TestingRAGApplication/TestingRAG.ipynb
section_1/setup.ipynb
For more details on MCP, see the documentation in create_local_rag/mcp_doc.txt.
For evaluation setup, refer to the DeepEval configuration in section_1/.deepeval/.deepeval.3. Run notebooks

Start with create_local_rag/local_rag_application.ipynb to build and persist your local RAG store.
Explore Section_2_usingLocalLLMWithActualDataUsingLangChain/setup.ipynb and Section3_TestingRAGApplication/TestingRAG.ipynb for evaluation and testing.
References
create_local_rag/local_rag_application.ipynb
create_local_rag/mcp_doc.txt
Section_2_usingLocalLLMWithActualDataUsingLangChain/setup.ipynb
Section3_TestingRAGApplication/TestingRAG.ipynb
section_1/setup.ipynb
For more details on MCP, see the documentation in create_local_rag/mcp_doc.txt.
For evaluation setup, refer to the DeepEval configuration in section_1/.deepeval/.deepeval.