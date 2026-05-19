# Agentic RAG System for IEEE Policy Documents

## Project Overview

This project implements an Agentic Retrieval-Augmented Generation (RAG) system for intelligent querying of IEEE policy documents. The system combines semantic retrieval, hybrid search (FAISS + BM25), reranking, and conversational memory to generate accurate and 
context-aware responses. Unlike traditional keyword-based systems, the workflow uses an intelligent agentic routing mechanism that dynamically decides whether to retrieve information from local documents, web sources, or both, based on the user query. 
The pipeline integrates document preprocessing, embedding generation, hybrid retrieval, reranking, and conversational question answering into a unified workflow.

## Objectives

The main objectives of this project are:

To build an intelligent document retrieval and question-answering system for IEEE policy documents.
To implement hybrid retrieval using semantic and keyword-based search techniques.
To improve retrieval relevance using reranking methods.
To support conversational querying with history-aware retrieval.
To reduce manual policy lookup effort through automated contextual search.
To create a scalable and modular RAG pipeline using modern LLM frameworks.

## Features

- PDF document preprocessing
- Hybrid retrieval (FAISS + BM25)
- MMR-based retrieval
- Reranking for improved relevance
- History-aware conversational retrieval
- Agentic routing between local documents and web search
- Context-aware answer generation using LLMs

## Technologies Used

- Python
- LangChain
- OpenAI API
- Embedding models
- FAISS
- BM25
- FlashRank
- LLM
- DuckDuckGo Search
- Jupyter Notebook
- dotenv

## Models Used

```text
Embedding Model: text-embedding-3-large
LLM: gpt-4o-mini
```

## System Workflow

```text
User Query
   ↓
History-Aware Query Reformulation
   ↓
Agentic Router
   ↓
Hybrid Retrieval (FAISS + BM25)
   ↓
MMR + Reranking
   ↓
Retrieved Context
   ↓
LLM Response Generation
   ↓
Final Answer
```

## Retrieval Methods

FAISS -->  Semantic similarity retrieval

BM25 --> Keyword-based retrieval

Hybrid Retrieval--> Combined semantic + keyword retrieval

MMR--> Reduces redundancy

Reranking--> Improves retrieval quality

History-Aware Retrieval--> Handles follow-up queries

## Input Output

The work has been carried out on text data and here is some example :

**TURN 1**

USER QUESTION: What about conflicts of interest?

REWRITTEN QUERY: What are the guidelines regarding conflicts of interest in the IEEE PSPB document?

ROUTE: LOCAL

ANSWER: Editors must ensure there is no conflict of interest or bias between referees and authors during the selection of referees for articles accepted for publication. Editors themselves are not allowed to serve as one of the two minimum-required referees. 

**TURN 2**

USER QUESTION: Are there any restrictions for editors acting as reviewers?

REWRITTEN QUERY: What are the restrictions for editors acting as reviewers according to the IEEE PSPB document?

ROUTE: LOCAL

ANSWER: Yes, editors are not allowed to serve as one of the two minimum-required referees for articles accepted for publication, to avoid conflicts of interest or bias.

**TURN 3**

USER QUESTION: Can they review their own papers?

REWRITTEN QUERY: Editors are prohibited from reviewing their own papers to prevent conflicts of interest and ensure impartiality in the review process.

ROUTE: LOCAL

ANSWER: No, editors must delegate editorial responsibility for any article they authored to another qualified person, as reviewing their own papers constitutes a conflict of interest and is therefore improper.

-------------------------------------------------------------------------------------------------------------------------------------------------------
**Test of a Web question:**

Q1. What are the latest public discussions on AI-generated content authorship in research publishing?

ROUTE: WEB

ANSWER:

 The latest public discussions on AI-generated content authorship in research publishing focus on several key issues:

1. **Authorship Attribution**: There is ongoing debate about how to attribute authorship to AI-generated content. Questions arise regarding whether AI tools should be credited as co-authors or if the human users who operate these tools should take full responsibility for the content.

2. **Ethical Considerations**: Discussions emphasize the ethical implications of using AI in research, including concerns about transparency, accountability, and the potential for misinformation. Researchers are urged to disclose the use of AI in their work to maintain integrity.

3. **Journal Policies**: Many academic journals are revising their policies to address AI-generated content. Some are considering guidelines on how to handle submissions that involve AI, while others are outright banning AI-generated papers.

4. **Impact on Peer Review**: The introduction of AI-generated content raises questions about the peer review process. There are concerns that AI could produce content that is difficult to evaluate for originality and quality.

5. **Legal and Copyright Issues**: The legal status of AI-generated works is also a topic of discussion, particularly regarding copyright ownership and the rights of the creators versus the AI systems.

These discussions reflect a growing recognition of the complexities introduced by AI in the realm of academic publishing.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------
**Test of a Both (Web + Local) question:**

Q1. Compare IEEE PSPB policy with recent public guidance on AI-generated content in academic publishing.

ROUTE: BOTH

ANSWER:

The IEEE PSPB policy emphasizes responsible and transparent use of AI tools in scholarly publishing, specifically requiring that any AI-generated content be disclosed in the Acknowledgments section of articles. It also prohibits IEEE reviewers from using public platforms to generate AI content for reviews to maintain confidentiality.

Recent public guidance on AI-generated content in academic publishing aligns with IEEE's stance, advocating for transparency and ethical use. It underscores the importance of disclosure and offers practical tips for authors on navigating the requirements of various publishers regarding AI content.

In summary, both the IEEE PSPB policy and recent public guidance stress the importance of transparency and ethical considerations in the use of AI-generated content in academic publishing, although specific details may vary.


## Conclusion

The project successfully demonstrates an Agentic RAG-based approach for intelligent IEEE policy document retrieval and question answering. By combining semantic retrieval, keyword search, reranking, and conversational context handling, the system provides accurate 
and context-aware responses while reducing manual search effort. The architecture is modular, scalable, and suitable for extension into larger enterprise knowledge retrieval systems.
