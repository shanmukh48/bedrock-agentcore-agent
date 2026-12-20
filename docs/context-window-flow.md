# Context Window — Process Flow

**One line to remember:** Context window = model's short-term memory desk — how many tokens it can see at once.

```mermaid
flowchart TD
    A["1. Prompt + chat history<br/>+ documents / RAG"] --> B["2. Tokenization<br/>text cut into tokens"]
    B --> C["3. Context window<br/>max tokens model can hold at once"]
    C --> D{"Fits inside window?"}
    D -->|Yes| E["4. Model reads all tokens<br/>predicts next token"]
    D -->|No, too long| F["Oldest / extra tokens<br/>dropped or summarized"]
    F --> E
    E --> G["5. Output tokens<br/>also use window space"]
    G --> H["6. Answer text"]
    C -.-> I["Example: 200K context<br/>about 150K words"]
    C -.-> J["Bigger window =<br/>longer documents, longer chat memory"]
```

## Simple words
- **Context window:** maximum tokens model can see in one go — input + output together.
- Like a desk: only papers on desk are visible. Extra papers must wait outside.
- If conversation gets too long, oldest parts may be dropped or summarized.
- Bigger window helps long documents and long chats, but more tokens usually cost more.
