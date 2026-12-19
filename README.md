# Bedrock + AgentCore Agent — Process Flow

Goal: ask a question → agent reads an S3 file → answer comes back.
Region: us-east-2 (Ohio). Account: sunrise (Free Plan).

## Diagram (Mermaid — paste into mermaid.live, GitHub, or Notion)

```mermaid
flowchart TD
    A["✅ Done: Free Plan account, root MFA on,<br/>$100 credit, $10/month budget + alerts"]
    B["1. You ask a question<br/>POST /ask {question: ...}"]
    C["2. API Gateway — front door<br/>public web address"]
    D["3. Lambda bridge — messenger<br/>calls AgentCore, returns answer"]
    E["4. AgentCore Runtime — agent home<br/>runs Strands agent code"]
    F["5a. Bedrock model — brain<br/>Claude Haiku / Amazon Nova"]
    G["5b. S3 tool — hands<br/>reads 1 text file from bucket"]
    H["6. Answer returns to you<br/>AgentCore → Lambda → API Gateway → you"]
    A --> B --> C --> D --> E
    E --> F
    E --> G
    F --> H
    G --> H
```

## Simple words

- Bedrock = brain
- AgentCore Runtime = agent's home
- S3 = file shelf
- Lambda = messenger
- API Gateway = front door
- IAM = permission slips (least-privilege at every step)

## Build order

1. Bedrock model access check
2. Agent code, test locally
3. Deploy to AgentCore Runtime
4. Lambda bridge
5. API Gateway `POST /ask`
6. End-to-end test (one curl question)
7. Cleanup note — delete API/Lambda/Runtime when done testing

## Tools to view/edit this diagram

- Free, no signup: https://mermaid.live — paste the mermaid code block above
- GitHub renders Mermaid automatically in README.md
- Lucidchart / draw.io (diagrams.net, free) — redraw with boxes if you want a polished picture for presentations
