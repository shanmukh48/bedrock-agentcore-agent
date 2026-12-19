# Learning Notes — Questions & Answers (started Dec 19, 2026)

Format: each topic = Question → Simple answer → Example → Check question.
Updated as we learn, one topic at a time, basics first, no rush.

## Q1. What is AWS? What is Amazon Bedrock?
- AWS: Amazon's cloud platform — rent computing, storage, and AI tools over the internet.
- Amazon Bedrock: a service inside AWS where you can use foundation models (Nova, Claude, Llama...) without running servers yourself.
- Providers in Bedrock = model vendor companies: Amazon, Anthropic, Cohere, DeepSeek, Google, Meta, Mistral AI, NVIDIA, and more.

## Q2. In AgentCore also we can use the foundation model, right?
- Yes. AgentCore is the agent's home/runtime; the agent uses a Bedrock foundation model as its brain, plus tools as hands.

## Q3. Do I have enough tokens?
- Tokens are pay-per-use from credits, not a fixed balance.
- Credits Dec 19, 2026: $120 (Free Plan $100 + $20 Budgets activity).
- Nova Lite: $0.06 / 1M input tokens, $0.24 / 1M output tokens.
- Roughly 800 million tokens of learning — more than enough.

## Q4. What is a prompt?
- Prompt = question + instructions.
- Question: what you want to know/do.
- Instructions: how you want the answer — format, length, tone, audience.
- Example weak prompt: "Explain RAG."
- Example strong prompt: "Explain RAG in 3 bullet points, simple words, for a beginner, with one AWS example."

## Topics queue (basics first)
1. Prompt — question + instructions ← current
2. LLM + foundation model
3. Token + tokenization
4. Context window
5. RAG
6. Agent + tools
7. Then: Bedrock playground test, AgentCore POC build
