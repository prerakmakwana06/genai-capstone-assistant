# GenAI Study & Career Assistant — Capstone Project (Module 06)

End-to-end Generative AI application integrating **LLM API, Prompt Engineering, RAG, Tool Calling, and Multi-Step Agent workflows**, built for the Codomax Digital Solutions Generative AI Virtual Internship.

## Live Demo
- **Live Web App:** https://prerakmakwana06.github.io/genai-capstone-assistant/

## System Architecture
```mermaid
flowchart LR
    U[User Query] --> A[Agent Router]
    A --> P[Prompt Engineering / Persona]
    A --> R[RAG Retriever<br/>Knowledge Base]
    A --> T[Tools<br/>Calculator & INR→USD]
    P --> L[LLM API / Demo Engine]
    R --> L
    T --> L
    L --> O[Grounded Response + Agent Trace]
```

## Components Integrated
- **LLM API & Error Handling:** Live OpenAI-compatible BYOK mode (session-only) plus zero-key Demo mode with error guardrails.
- **Prompt Engineering:** Switchable system personas (`Study Mentor`, `Career Coach`, `RAG Analyst`).
- **RAG Pipeline:** Editable in-browser knowledge base with retrieval injected directly into the LLM prompt.
- **Tools & Agents:** Automatic tool detection (`Calculator`, `INR→USD` converter) with full execution trace displayed per turn.
