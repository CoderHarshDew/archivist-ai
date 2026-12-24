# Development Log

## Initial Design Creation

**THIS WAS AN INCORRECT DECISION AND HAS BEEN UPDATED** [**HERE**](#architecture-design-correction---1)

Date: `24-Dec-2026`

Initial architecture design was made, consisting of five components:

1. Main User Interface
2. Prompt Engine
3. User Reading Progress Knowledge Base
4. LLM Model
5. Vector Database

## Decision on UI

Date: `24-Dec-2026`

The decision for whether to make the UI or not hasn't been made yet. Both options are viable:

1. We will definitely need a UI so that the user can interact with the system. 
2. However, if our system is to be integrated with other systems, i.e., readers then making two separate apps might not be appropriate and the UI in that case would have to be integrated into the reader app(s).

For now, it has been decided that for the first release a UI should be added, and if later integration into apps is implemented, it could be removed as per need.

There is also the possibility of keeping both so user can freely choose.

## Model Choices

Date: `24-Dec-2026`

Upon research, Qwen2.5 4B was selected as the LLM model. This 4B model is expected to run smoothly in the development machine/environment. Additionally, it provides reasoning/thinking capabilities. 

Together with this, a combination of Qwen3-Embedding-0.6B and BM25 combined via Reciprocal Rank Fusion (RRF) was decided as the embedding models (engine). Qwe 3-Embedding-0.6B provides higher semantic MTEB score and a bigger (32K) Context, meanwhile BM25 provides exact keyword precision, making this combination ideal for novel discussions where semantic understanding and exact nouns (character names, places, moves etc.) are important.

## Architecture Design Correction - 1

Date: `24-Dec-2026`

The initial design was based on a misconception regarding RAG pipeline that vector database connects directly to LLM. Hence, the design was changed to reflect the correct RAG pipeline.

The system now consists of following components:

1. Main User Interface
2. Embedding Engine
3. Knowledge Retrieval Module
4. User Reading Progress Knowledge Base
5. Vector Database
6. Prompt Engine
7. LLM model  

For more detail check [Design Doc](design_doc.md)