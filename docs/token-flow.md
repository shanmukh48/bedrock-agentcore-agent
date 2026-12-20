# Tokens — Process Flow

**One line to remember:** Text → Tokens → Model predicts next token → Answer

```mermaid
flowchart TD
    A["1. Your text / prompt<br/>How was the weather today?"] --> B["2. Tokenization<br/>cut text into small pieces"]
    B --> C["3. Tokens<br/>word / part of word / number / punctuation"]
    C --> D["4. Input tokens<br/>tokens you send to model"]
    D --> E["5. Foundation model / LLM<br/>reads tokens, predicts next token"]
    E --> F["6. Output tokens<br/>tokens model writes back"]
    F --> G["7. Answer text<br/>tokens joined back into words"]
    C -.-> H["smart = usually 1 token<br/>not 5 letters = 5 tokens"]
    C -.-> I["I love artificial intelligence!<br/>about 5 tokens, depends on tokenizer"]
```

## Simple words
- **Token:** small piece of text — word, part of word, number, or punctuation mark.
- **Tokenization:** cutting text into tokens.
- Rough English rule: 1 token ≈ 4 characters ≈ 0.75 word. 100 tokens ≈ 75 words.
- **Input tokens:** what you send. **Output tokens:** what model replies.
- Exact count depends on the model tokenizer.
