<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0b3d91,100:2f6fdf&height=170&section=header&text=Roushan%20Kumar&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Backend%20Engineer%20%7C%20Java%20%26%20Python%20%7C%20Agentic%20AI&descSize=17&descAlignY=58" />

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=900&color=2F6FDF&center=true&vCenter=true&width=720&lines=Software+Developer+%40+AlertEnterprise;Java+%2B+Spring+Boot+REST+APIs+and+microservices;Agentic+AI+with+LangChain%2C+LangGraph%2C+RAG+and+MCP;Connecting+Python+AI+services+to+Java+backends" alt="Typing intro" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/roushan-kumar-946a60243"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:raushanpco@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <img src="https://komarev.com/ghpvc/?username=Roushanshah&style=for-the-badge&color=2f6fdf&label=PROFILE+VIEWS" />
</p>

## About me

```yaml
role:        Software Developer @ AlertEnterprise
experience:  2 years (enterprise security software)
backend:     [Java, Spring Boot, Spring Security, REST APIs, Microservices]
ai:          [Python, Django, LangChain, LangGraph, RAG, MCP]
data:        [PostgreSQL, Redis, Kafka, pgvector]
focus:       Making AI agents work safely with real enterprise backends
interests:   [Distributed systems, Event-driven architecture, LLM tooling]
```

## What I build

**Backend engineering**
- REST APIs and service-layer business logic in Java and Spring Boot
- Authentication, role-based authorization and multi-tenant access control
- Asynchronous processing with `CompletableFuture` and event-driven flows with Kafka
- Unit and regression tests with JUnit and Mockito

**Agentic AI**
- LLM workflows with intent routing, tool calling and human-in-the-loop approval
- Retrieval-Augmented Generation: document ingestion, chunking, embeddings and semantic search
- Model Context Protocol (MCP) servers that expose backend operations to AI agents with OAuth and role checks

### The pattern I work with most

```mermaid
flowchart LR
    U[User request] --> R{Intent router}
    R -->|needs knowledge| K[RAG retrieval<br/>vector search]
    R -->|needs an action| T[MCP tools]
    K --> L[LLM]
    T --> G[Guardrails and<br/>permission checks]
    G --> H{Human approval<br/>for writes}
    H -->|approved| B[Java / Spring Boot<br/>backend APIs]
    B --> L
    L --> A[Grounded response]
```

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,py,django,postgres,redis,kafka,mongodb&perline=8" />
  <br/>
  <img src="https://skillicons.dev/icons?i=docker,aws,git,react,nextjs,ts,js,idea&perline=8" />
</p>

| Area | Technologies |
|---|---|
| **Languages** | Java, Python, SQL, JavaScript, TypeScript |
| **Backend** | Spring Boot, Spring Security, Django, Django REST Framework, REST APIs, Microservices |
| **AI / LLM** | LangChain, LangGraph, RAG, MCP (FastMCP), Tool Calling, Prompt Engineering, AWS Bedrock |
| **Vector search** | pgvector, Qdrant, FAISS |
| **Data and messaging** | PostgreSQL, Redis, Apache Kafka, MongoDB |
| **Testing** | JUnit, Mockito, Spring Boot Test |
| **Tools** | Docker, Git, AWS, IntelliJ IDEA |

## Featured projects

<details open>
<summary><b>OpsNexus: DevOps operations platform</b></summary>
<br/>

A microservices platform for managing service catalogs, environments, deployments and pipeline runs.

```mermaid
flowchart LR
    UI[React + TypeScript<br/>dashboard] --> API[Spring Boot API<br/>Spring Security, multi-tenant RBAC]
    API --> DB[(PostgreSQL)]
    API --> C[(Redis cache)]
    API -->|deployment events| KF[[Kafka]]
    KF --> W[Deployment workers<br/>durable checkpoints, recovery]
    W --> DB
```

- **Multi-tenant security:** authentication, role-based authorization and organization-level access control
- **Reliable workflows:** deployment steps save durable checkpoints, so a failed worker resumes where it stopped
- **Event-driven:** services communicate through Kafka, keeping them decoupled
- **Stack:** Java, Spring Boot, Spring Security, Kafka, Redis, PostgreSQL, React, TypeScript, Docker

</details>

<details>
<summary><b>Quickquip: real-time web application</b></summary>
<br/>

A full-stack app with live updates synchronized across connected clients using event-driven messaging.

**Stack:** Next.js, TypeScript, Pusher

</details>

<details>
<summary><b>EduLinker: online learning platform</b></summary>
<br/>

A learning platform with course management, content access, user authentication and ratings, backed by REST APIs.

**Stack:** MongoDB, Express, React, Node.js, Redux

</details>

## GitHub activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Roushanshah&show_icons=true&hide_border=true&theme=tokyonight&include_all_commits=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Roushanshah&layout=compact&hide_border=true&theme=tokyonight" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=Roushanshah&hide_border=true&theme=tokyonight" />
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2f6fdf,100:0b3d91&height=90&section=footer" />
