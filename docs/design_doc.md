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

### Process Flow:

1. User enters a prompt via the `Main User Interfact`.
2. The input is processed and given to the `Embedding Engine` which converts it into a vector.
3. The vectors are passed to `Knowledge Retrieval Module` which fetches relevant information from `Vector Database` based on user's reading progress stored in `User Reading Progress Knowledge Base`.
4. This retrieved information is fed into the prompt engine.
5. The prompt engine converts the retrieved information and raw user input into a structured prompt. 
6. The structured prompt is given to LLM which then generates a response.
7. This response is forwarded to the user interface.

Last Modified: `24-Dec-2026`

---

## Main User Interface

Not yet decided and will be covered later in the development.