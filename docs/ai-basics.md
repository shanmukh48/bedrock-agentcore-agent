# AI Basics — High-Level Flow

Remember one line: **Text → Tokens → Model predicts next token → Answer**

```mermaid
flowchart TD
    A["1. Your text / prompt<br/>question + instructions"]
    B["2. Tokens — tokenization<br/>text cut into pieces, model reads numbers, cost = tokens"]
    C["3. Context window<br/>short-term memory desk, bigger = more text at once"]
    D["4. Foundation model / LLM — brain<br/>predicts most likely next token, again and again"]
    E["5a. RAG<br/>search your documents, give pages to model, then answer"]
    F["5b. Tools / Agent<br/>call S3, APIs, database — hands to do work"]
    G["6. Answer<br/>tokens joined back into readable text"]
    A --> B --> C --> D
    D --> E --> G
    D --> F --> G
```

## Simple words
- LLM: large language model, trained to predict next token
- Foundation model: big general model you build apps on (Nova, Claude, Llama)
- Token: piece of a word; pricing and limits count tokens
- Tokenization: cutting text into tokens
- Context window: max tokens model can see at once (prompt + answer)
- RAG: Retrieval-Augmented Generation — search first, then generate with found data
- Agent: model + tools + loop, can take actions, not only chat

## AWS map
- Bedrock = model shelf, many providers (Amazon, Anthropic, Meta, Mistral, Cohere, DeepSeek...)
- AgentCore = agent home/runtime
- S3 / Knowledge Bases = your documents for RAG
