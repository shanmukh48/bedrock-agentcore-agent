# Foundation Model / LLM — Process Flow

**One line to remember:** Foundation model = big base brain. LLM = language-focused foundation model. It predicts next token, one by one.

```mermaid
flowchart TD
    A["1. Huge training data<br/>books, web, code, conversations"] --> B["2. Foundation model<br/>big base model trained on huge data"]
    B --> C["3. LLM<br/>Large Language Model<br/>language-focused type"]
    C --> D["4. Your prompt<br/>input tokens in context window"]
    D --> E["5. Predict next token"]
    E --> F["6. Add token, predict again<br/>repeat one by one"]
    F --> G["7. Output tokens"]
    G --> H["8. Answer text"]
    B -.-> I["Examples: GPT, Claude,<br/>Gemini, Nova, Llama"]
    C -.-> J["ChatGPT / Muse / Gemini<br/>apps built on LLMs"]
```

## Simple words
- **Foundation model:** big base model trained on huge amount of data, can be shaped for many jobs.
- **LLM:** Large Language Model — foundation model focused on language (text in, text out).
- Core job: read tokens so far, predict next token, repeat until answer complete.
- In AWS Bedrock, you pick a foundation model / LLM from providers like Amazon, Anthropic, Meta.
