---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---
{{% notice warning %}}
⚠️ **Note:** The information below is for reference purposes only. Please **do not copy verbatim** for your report, including this warning.
{{% /notice %}}

# AUTOMATE MEDICAL CODING WITH STEP FUNCTIONSA AND AMAZON BEDROCK AGENTCORE

## Overview ##
This blog demonstrates how to automate clinical medical coding by combining deterministic orchestration via **AWS Step Functions** with bounded AI reasoning using **Amazon Bedrock AgentCore**. It implements a cost-effective, safety-first workflow that prioritizes exact lookups and safety block-lists, only escalating ambiguous clinical terms to an AI agent for semantic evaluation while keeping all final routing decisions auditable and human-supervised.

## Research Process ## 
* **Domain Problem Identification:** Investigated the critical challenges in clinical trial data processing, where converting free-text verbatims into controlled medical dictionaries (**MedDRA**/**WHODrug**) is safety-critical yet burdened by tedious, repetitive manual reviews.

* **AI Risk & Feasibility Assessment:** Evaluated the risks of unconstrained LLMs, identifying pitfalls such as non-deterministic execution paths, high token costs, and difficulties in generating reproducible audit trails for regulatory compliance.

* **Architectural Framing:** Formulated the **"cheapest-first, deterministic-first"** paradigm:
  * Enforcing a clear separation of concerns where **Step Functions** owns the sequence and approval gates, while the **AI Agent** acts strictly within a single, bounded step.
  * Leveraging **Amazon Aurora PostgreSQL Serverless v2** with **pgvector** to consolidate relational dictionary reference data and semantic embeddings into a single store.

## Main Topics Covered ##
* **Deterministic Orchestration vs. Bounded Reasoning:** Establishing clear boundaries between a predictable state machine and probabilistic LLM reasoning.

* **Tiered Escalation Pipeline:**
  * **Safety Block-list:** Immediate interception of broad or dangerous terms (e.g., *"HAEMORRHAGE"*) without running models.
  * **Exact & Synonym Matching:** Low-cost database lookup for clear-cut cases.
  * **Agentic Semantic Matching:** Invoking **Bedrock AgentCore** only on misses or ambiguous terms.

* **Amazon Bedrock AgentCore Integration:** Utilizing optimized **invokeHarness** integrations, declarative system prompts, and Model Context Protocol (**MCP**) tools via **AgentCore Gateway**.

* **Audit Trails & Lineage:** Storing full medical hierarchical paths and reasoning justifications to support regulatory compliance and clinical validation.

## Knowledge Gained ##
* **Bounded AI Design Patterns:** Deepened understanding of how to constrain generative models so they make local evaluations without determining global system flow.

* **Serverless AI Architectures:** Mastered the integration of **AWS Step Functions**, **AWS Lambda**, **Bedrock AgentCore**, and **Aurora Serverless v2** for real-world production workloads.

* **Healthcare Compliance Principles:** Learned how to meet stringent regulatory standards (such as **HIPAA** and **GxP**) through immutable execution histories and deterministic fallback mechanisms.

## Skills Developed ##
* **State Machine Engineering:** Crafting fault-tolerant, auditable **AWS Step Functions** workflows with score-threshold routing and retry strategies.

* **Agent Harnessing & Tool Calling:** Defining scoped tool contracts, structuring semantic search queries, and leveraging **MCP-based integrations**.

* **Cloud Cost Optimization:** Implementing tiered data filtering to intercept repetitive tasks before they reach costly foundation model endpoints.

## Reflection ##
* The most compelling takeaway is that **generative AI yields the highest value when it is not the default execution layer**. AI should be reserved for judgment calls and semantic ambiguity rather than predictable data matching.

* Enforcing governance outside the model—by keeping routing logic in the orchestrator—provides a blueprint for safely adopting AI in highly regulated, mission-critical industries.

## Image
![Medical coding workflow solution architecture](/ManTMSE192168/images/L1.png)
<p align="center"><em>Figure 1: Medical coding workflow solution architecture.</em></p>

<br>

![Medical coding decision flow with the three terminal outcomes in UML activity notation](/ManTMSE192168/images/L1.1.png)
<p align="center"><em>Figure 2: Medical coding decision flow with the three terminal outcomes in UML activity notation.</em></p>

## Link ##
- AWS Architecture Blog: [Automate medical coding with Step Functions and Amazon Bedrock AgentCore](https://aws.amazon.com/vi/blogs/architecture/automate-medical-coding-with-step-functions-and-amazon-bedrock-agentcore/)

- Facebook Post: [Automate medical coding with Step Functions and Amazon Bedrock AgentCore](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2328653041232988/?rdid=aHJ2Y7kir5Vzkshe#)
