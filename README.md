<p align="center">
  <img src="./banner.svg" alt="Shubham Tharwani, Backend Tech and AI Lead, building agentic AI in production" width="100%">
</p>

# Hi, I'm Shubham 👋

**Backend Tech & AI Lead.** I build agentic AI systems that run in production, on top of backends that don't fall over.

I lead the AI engineering team at TextileGenesis, a supply-chain traceability platform for fashion and luxury brands, where we ship AI that replaces manual document checks. Before AI, I spent 6 years building that platform in Java, Spring Boot and MongoDB.

## What I build

- Multi-agent systems on **Amazon Bedrock** and **Google Cloud Vertex AI**
- Serverless AI backends on **AWS Lambda**, DynamoDB and AppSync
- Agent communication with **MCP** and **A2A**
- Backend services in **Java, Spring Boot and MongoDB**

## Featured projects

| Project | What it is | Stack | Result |
|---|---|---|---|
| **B4Bharat** · [write-up](https://www.linkedin.com/feed/update/urn:li:activity:7448490014054834176/) | 3-agent serverless AI system for farmers: crop advice, live mandi prices, credit scoring without land ownership | AWS Lambda, Bedrock (Claude), DynamoDB, AppSync, Python | 1st Runner-Up, AI for Bharat (AWS), out of 1,400+ working prototypes |
| **A4AI** | Multi-agent teaching assistant for low-resource, multigrade schools | Vertex AI, Firebase, A2A | Top 15 in our problem statement, Google Cloud Agentic AI Day |

### How B4Bharat works

```mermaid
flowchart LR
    U[Farmer app] --> API[AppSync GraphQL]
    API --> A1[Agronomist agent]
    API --> A2[Market Maker agent]
    API --> A3[Agro-Credit agent]
    A1 & A2 & A3 --> LLM[Amazon Bedrock · Claude]
    A1 & A2 & A3 --> DB[(DynamoDB)]
    A2 --> F{Live mandi API up?}
    F -- yes --> L[Live prices]
    F -- no --> C[Cached prices]
    C -. stale .-> M[MSP fallback]
```

Each agent runs as its own AWS Lambda function, so idle agents cost nothing. Code and full write-ups for both projects are coming to this profile.

## How I think about AI systems

- **Design for failure.** Live data breaks, so every agent I build has a fallback: live API, then cache, then a safe default.
- **Architecture outlasts prompts.** Models change every quarter; good system design keeps working.
- **Ship to real users.** A demo proves an idea; a customer using it proves the system.

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=py,java,spring,mongodb,dynamodb,aws,gcp,firebase,graphql&perline=9" alt="Python, Java, Spring, MongoDB, DynamoDB, AWS, Google Cloud, Firebase, GraphQL">
</p>

`Amazon Bedrock` `Vertex AI` `AWS Lambda` `MCP` `A2A` `RAG` `Multi-agent systems` `Microservices`

## Learning

MS in Machine Learning and AI, Liverpool John Moores University with IIIT Bangalore (2027).

## Find me

[LinkedIn](https://www.linkedin.com/in/shubham-tharwani) · shubham.tharwani1847@gmail.com · shubh.ttharwani@gmail.com
