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

Upon research, Qwen3.5 4B was selected as the LLM model. This 4B model is expected to run smoothly in the development machine/environment. Additionally, it provides reasoning/thinking capabilities. 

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

## Vector DB choice

Date: `24-Dec-2026`

Upon research, Qdrant was chosen as Vector DB for the system. It can be run locally and has built in support for BM25 and RRF. However, locally it can only support single process mode, meaning only one process can access the database at a time.

## Disk & RAM optimization (for Embedding and Vector DB)

Date: `24-Dec-2026`

For EPUBs, a Vector DB takes almost as much space in Disk and RAM as the total EPUB size. Considering an EPUB is usually around 2 MB (unextracted) and 5 MB (extracted) and the  example observed (7 MB unextracted and 17 extracted) we can at least accommodate 30 EPUBs in our Vector DB (under 1 GB size) which is plenty for the prototype.

The selected embedding model Qwen-Embedding-0.6B supports Matryoshka Representation Learning (MRL) allowing us to slice off the end of embedding vectors to shrink dimensions effectively reducing vector sizes for both RAM & Disk. Meanwhile, BM25 is much lighter as it only stores the exact words that appear in text chunk.

The selected Vector DB, Qdrant, supports Hierarchical Navigable Small World (HNSW) Indexing and Memory Mapping (mmap) which would allow us to load a small index of vectors for a quick query and then load specific parts of Vector DB as needed. Coupling it with int8 quantization + oversampling + re-scoring we could reduce our RAM load, as this would allow us to do int8 lookups which are faster than float32 lookups, and oversampling and re-scoring would ensure we do not suffer accuracy loss.

## Context Size Decision

Date: `24-Dec-2026`

Although Qwen3.5 4B supports 32K context size, using 400 - 500 is a better choice as using larger context would make the vector an average of everything reducing retrieval accuracy. Hence, a context size of 500 tokens has been decided.

## Implementation of EPUB embedding

Date: `25-Dec-2026`

The overall architecture design was refined, adding the process of embedding raw EPUBs and storing them into the Vector DB.

For more detail check [Design Doc](design_doc.md)

## Dimension Size

Date: `25-Dec-2026`

It has been decided that we're implementing MRL into the system, allowing us to shrink dimension sizes accordingly. 

On 500 Token chunks the ideal dimension sizes (expected) are 1024, 512 and 256. The default will be set to 1024 and on need it may be shrunk to 512 or 256.

## L2 Norm fix

Date: `25-Dec-2026`

Applying MRL and shrinking dimension size may change the L2 Norm, and it may no longer be equal to 1.0. This would make the search corrupt (if vector A had more info in the first 512 dimensions and B didn't, A would have unfair advantage over B) or extra runtime compute as maths become complex. This would result in inaccurate and slow retrievals, impacting system performance.

To solve this L2 normalization should be implemented.

## Vector DB Redundancy

Date: `25-Dec-2026`

Each embedding model is trained differently and utilizes different internal mathematical operations to convert raw text into vectors. Due to this, if model A uses its encoding to query a database build on model B's encoding, the retrieval is random and broken. 

To fix this issue each model must get its own corresponding vector database, creating redundancy. For this system, redundancy is important as it utilizes a hybrid embedding approach.

## Text Processing

Date: `25-Dec-2026`

The system uses Qwen3-Embedding-0.6B and BM25. 

Qwen3-Embedding-0.6B's performance would have a negative impact from processing steps like stop word removal, stemming and lemmatization, as it relies on natural grammar, punctuations and sentence structures. For this model the only processing needed would be raw text extraction and whitespace normalization. This would need to be built.

Unlike Qwen3-Embedding-0.6B, BM25 operates on exact lexical term matches, so it does not need grammar, punctuation or sentence structures. Hence, it benefits from text processing steps. Qdrant has built-in BM25 text processing, which can be utilized for this purpose so there is no need to build a text parser for this.  

## Frontend Stack

Date: `25-Dec-2026`

It was decided that initially a frontend should be made to allow easy interaction with the system.

For frontend, PySide6 and Qt designer were chosen. Qt designer allows easily making frontend (.ui files) via a GUI, while with PySide6 integrating the frontend with backend becomes relatively easy. The frontend created by these would also be light-weight as it uses native OS widgets.

## LLM Inference Engine

Date: `26-Dec-2026`

It was decided that llama.cpp would be used as the LLM inference engine because it is faster than its alternatives and provides direct GGUF control.

## Development order

Date: `26-Dec-2026`

It was decided that using Qt Designer, the frontend would be made first so that it is easy to interact with the system during development.

## Development Plan

Date: `26-Dec-2026`

The plan for the development of Novel-Archivist-AI is to follow an Agile SDLC like approach. The system would be built in stages or sprints, each adding one new functionality into the system. Each stage would provide one complete, interactable and change-visible (the modification done in the system would be visible to end user) version of the system. 

The planned stages are:

### 1. Basic Chatbot

The system would have a front-end connected with an LLM model and be capable of chat. The prompt engine would be implemented for better performance, but it would not provide additional information to the chatbot and just refine user input. The chatbot would also have a chat history, however, user information "memory" would not  persist across chats.

### 2. Personalized Chatbot

This stage would enable the chatbot to generate memory from chats, which persist across chats. 

### 3. RAG Implementation

In this stage, RAG would be completely implemented, allowing model to answer questions based on novels, however the model would not be aware of user reading progress at this point and hence it'd provide answers based on the entire novel instead of upto user reading progress.

### 4. Anti Spoiler Guardrails

This stage would implement the necessary guardrails to prevent the chatbot from providing spoilers. This and including any other feature that may need user preference would be made configurable from the settings.

### 5. Advanced Setup (Optional)

This stage would not modify the system directly, but would make the setup more advanced, allowing user to select from a range of different models and features. The system would also have  "preset setup configurations" so that a non-technical user can select one suitable for them. This stage may or not get implemented. 