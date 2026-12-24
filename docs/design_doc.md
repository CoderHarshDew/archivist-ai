# Design Doc

## Overall Architecture Design

![architecture design image](../images/archivist-ai%20architecture-diagram.png)

### Components:

- **Main User Interface:** Provides a GUI for the user to interact with, a bridge between user and system.
- **Prompt Engine:** Converts user input into structured prompts for the LLM Model.
- **User Reading Progress Knowledge Base:** Stored information regarding user's reading progress.
- **LLM Model:** The model responsible for providing responses.
- **Vector Database:** The place where novels are stored in embeddings.  

### Process Flow:

1. User enters a prompt via the `Main User Interfact`.
2. This input is passed to the `Prompt Engine`.
3. `Prompt Engine` then converts the input into a structured prompt for the `LLM Model`.
4. During step 3, `Prompt Engine` also adds user reading progress into prompt so the model does not provide spoilers. This can be later configured as optional, either via a prompt or a checkbox.
5. `LLM Model` retrieves relevant information from the vector database and creates its response.
6. Response is shown on the `Main User Interface`.

Last Modified: `24-Dec-2026`

---

## Main User Interface

Not yet decided and will be covered later in the development.