# Design Doc

## Overall Architecture Design

![architecture design image](../images/archivist-ai%20architecture-diagram.png)

### Components:

1. Main User Interface
2. Embedding Engine
3. Knowledge Retrieval Module
4. User Reading Progress Knowledge Base
5. Vector Database
6. Prompt Engine
7. LLM model
8. RAW EPUBs

### Process Flow:

### User Query Flow

1. User enters a prompt via the `Main User Interfact`.
2. The input is processed and given to the `Embedding Engine` which converts it into a vector.
3. The vectors are passed to `Knowledge Retrieval Module` which fetches relevant information from `Vector Database` based on user's reading progress stored in `User Reading Progress Knowledge Base`.
4. This retrieved information is fed into the prompt engine.
5. The prompt engine converts the retrieved information and raw user input into a structured prompt. 
6. The structured prompt is given to LLM which then generates a response.
7. This response is forwarded to the user interface.

### EPUB Embedding Flow

1. The Raw EPUB files are passed to `Embedding Engine`.
2. It splits them into chunks of 500 tokens and converts them into vectors.
3. These vectors are written into `Vector DB`.

Last Modified: `25-Dec-2026`

---

## Main User Interface

Not yet decided and will be covered later in the development.