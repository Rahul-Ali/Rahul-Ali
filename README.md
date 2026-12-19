<div align="center">

# Rahul Ali

### AI Platform Engineer &nbsp;|&nbsp; Agentic AI &amp; RAG Platforms &nbsp;|&nbsp; AWS Bedrock, ECS &amp; Azure &nbsp;|&nbsp; SRE @ 300K+ Scale

*"I build AI platforms that don't just assist — they power 300,000+ users and autonomous SRE agents to execute reliably at enterprise scale."*

<p>
  <a href="https://www.linkedin.com/in/rahulalisde/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" />
  </a>
  <a href="mailto:rahulali434@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/Rahul-Ali">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

</div>

---

## Executive Overview

I am a **Senior AI/ML Platform Engineer** with **4+ years** of experience operating at the intersection of **AI Architecture, AWS Solutions Architecture, AI Observability & Evals, and Site Reliability Engineering (SRE)**.

- **Current — JPMorganChase (JPMC):** Building, managing, and ensuring SRE reliability for a **large-scale enterprise AI platform serving 300,000+ users**—a self-service GenAI & Agentic platform (comparable to **Claude / Gemini** workspaces) where teams build custom **AI agents** and high-precision **RAG** workflows across **AWS Bedrock, AWS ECS, and Azure**. Alongside platform engineering, I architect an **Autonomous SRE Incident Resolution Agent** (agent harness, signal graphs, **Neo4j** graph memory & vector memory) and **platform-wide AI observability & modern evals** powered by **Arize Phoenix**.
- **Previous — Verizon:** Sole architect (`0 → 1`) of an Enterprise Agentic AI Load Testing Platform that scaled to **1M+ concurrent simulated users** at **sub-500ms P99 latency**, cut manual QA effort by **80%**, and delivered **$1.5M+ in annual cost savings**.

> **Engineering Philosophy:** Production AI agents require more than prompts—they require a **deterministic harness, multi-layer memory (Graph + Vector), end-to-end AI observability, automated evals, and resilient SRE infrastructure**.

---

## Core Architecture & Engineering Focus

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🤖 AI Platform, Agent Harness &amp; Memory</h3>
      <ul>
        <li><strong>Self-Service Agent &amp; RAG Platforms:</strong> Claude/Gemini-style enterprise AI platforms enabling teams to build custom agents and RAG-as-a-Platform pipelines (hybrid retrieval, reranking, grounding).</li>
        <li><strong>Autonomous SRE Incident Agent:</strong> Production agent harness using <strong>Signal Graphs</strong> to correlate alerts, logs, metrics, and traces for automated root-cause analysis (RCA).</li>
        <li><strong>Multi-Layer Agent Memory:</strong> <strong>Graph Memory (Neo4j)</strong> for service topology, blast-radius &amp; runbook graphs paired with <strong>Vector Memory</strong> for episodic/semantic recall.</li>
        <li><strong>Orchestration Frameworks:</strong> <strong>LangGraph, Google ADK, Model Context Protocol (MCP)</strong>, stateful execution loops, and tool-use governance.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🔭 AI Observability, Evals, Cloud &amp; SRE</h3>
      <ul>
        <li><strong>Platform AI Observability &amp; Evals:</strong> End-to-end tracing and modern evaluation pipelines using open-source <strong>Arize Phoenix</strong>, <strong>LangSmith</strong>, and <strong>OpenTelemetry</strong>—covering <em>LLM-as-a-Judge</em>, RAG faithfulness/groundedness, hallucination checks, and agent trajectory/tool-call accuracy.</li>
        <li><strong>AWS Bedrock, ECS &amp; Multi-Cloud:</strong> Bedrock Runtime, Agents, Knowledge Bases, Guardrails, <strong>AWS ECS</strong>, Lambda, EC2, S3, FSx, IAM, <strong>Azure</strong>, and <strong>GCP</strong>.</li>
        <li><strong>Enterprise SRE &amp; AIOps Tooling:</strong> Production telemetry, alerting, and log/trace correlation across <strong>Dynatrace, Datadog, Splunk, Grafana, and Kibana</strong>.</li>
        <li><strong>Distributed Backends &amp; DevOps:</strong> Python (FastAPI), Node.js, GraphQL, gRPC, Redis caching, Docker, Ansible, Jenkins, and Nginx.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Experience & Impact Highlights

### 🏦 JPMorganChase (JPMC) — *Software Engineer II, AI/ML Platform Reliability*
`Jun 2026 – Present · Bengaluru, India`
- **300K+ User Enterprise AI Platform:** Managing, building, and maintaining core platform infrastructure and SRE reliability for an enterprise-wide AI platform serving **300,000+ users** across **AWS Bedrock, AWS ECS, and Azure**.
- **Autonomous SRE Incident Resolution Agent:** Architecting an advanced SRE agent with a structured **agent harness**, **signal graph correlation**, **Neo4j graph memory**, and **vector memory** integrated with **Dynatrace, Datadog, and Splunk** for automated incident triage and root-cause analysis.
- **Platform-Wide AI Observability & Evals (Arize Phoenix):** Built centralized LLM & agent observability and automated modern eval suites (**Arize Phoenix, OpenTelemetry, LangSmith**) measuring faithfulness, hallucination rates, tool-call accuracy, and agent trajectories across platform workloads.
- **Agent Builder & RAG-as-a-Platform:** Architecting high-level **RAG** and self-service agent creation primitives enabling teams to build and deploy custom agents with enterprise guardrails and strict SLOs.

### 🚀 Verizon — *Software Development Engineer II → SDE-I*
`Apr 2022 – May 2026 · Hyderabad, India`
- **0 → 1 Enterprise Agentic AI Platform:** Sole architect & lead engineer for an autonomous multi-agent load testing platform (**LangGraph, Gemini, MCP**) automating test scenario generation, distributed execution, and real-time bottleneck analysis.
- **Extreme Scale & Latency:** Re-engineered core services and databases (**Redis** caching, rate limiting, horizontal **InfluxDB** scaling) to sustain **1M+ concurrent simulated users** at **sub-500ms P99 latency**.
- **Measurable Business Impact:** Delivered an **80% reduction in manual QA effort**, **70% reduction in team dependency**, and **$1.5M+ in annual cost savings**.
- **Microservices & APIs:** Engineered **GraphQL** (cutting payload sizes by **30%**), **gRPC** inter-service meshes, **50+ production REST APIs** (FastAPI & Node.js), live React.js KPI dashboards, and automated AWS/Ansible/Jenkins CI/CD pipelines.

---

## Technical Stack

<div align="center">

**AI Platforms, Agent Memory &amp; Observability / Evals**

![AWS Bedrock](https://img.shields.io/badge/AWS_Bedrock-232F3E?style=for-the-badge&labelColor=FF9900)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Google ADK](https://img.shields.io/badge/Google_ADK-4285F4?style=for-the-badge&logo=google&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=anthropic&logoColor=white)
![Arize Phoenix](https://img.shields.io/badge/Arize_Phoenix-FF6B4A?style=for-the-badge)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j_Graph_Memory-008CC1?style=for-the-badge&logo=neo4j&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white)

**Cloud, SRE &amp; Enterprise Observability**

![AWS ECS](https://img.shields.io/badge/AWS_ECS_%26_Cloud-232F3E?style=for-the-badge&labelColor=FF9900)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Dynatrace](https://img.shields.io/badge/Dynatrace-1496FF?style=for-the-badge&logo=dynatrace&logoColor=white)
![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=for-the-badge&logo=datadog&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=for-the-badge&logo=splunk&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

**Backend, APIs, Data &amp; DevOps**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![NodeJS](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

</div>

---

## Certifications & Recognition

- **[Google AI Professional Certificate](https://coursera.org/share/7d0fc893fbece9930c008978dfca9d12)** — *Google (Issued Apr 2026)*
- **[Oracle Cloud Infrastructure 2025 Certified Generative AI Professional](https://catalog-education.oracle.com/pls/certview/sharebadge?id=F39A28D44574E6D38B9046220818C2FFE59B668DAE7CBDDACDD4B3F9B04F27FB)** — *Oracle (Oct 2025 – Oct 2027)*
- **2× MD Level Recognition (Issued by VP)** & **Director-Level Spotlight Award** — *Verizon (2023–2024)*
