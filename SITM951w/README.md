# 2026 Tech Radar – Telco + Fintech

**Technology Strategy & Adoption Guide**  
*Mid-sized South African Telco with Growing Fintech Business*

## Overview

This Tech Radar provides a clear, opinionated view of the technologies, tools, techniques, and platforms we recommend for our organization in 2026.

With **2 million subscribers** and **R18 billion annual turnover**, we operate in a highly regulated environment where **innovation must be balanced with compliance, security, reliability, and cost control**. 

This radar guides our technology decisions across network operations, customer experience, embedded finance, fraud prevention, and digital transformation initiatives.

## Purpose

- Communicate what technologies are safe to adopt today  
- Reduce decision fatigue for engineering and product teams  
- Highlight strategic focus areas for 2026  
- Balance innovation with regulatory and operational risk management

## Key Themes for 2026

- Moving from AI experimentation to **disciplined, governed adoption**
- **Compliance, security, and auditability** are non-negotiable
- Prefer **incremental modernisation** over risky big-bang rewrites
- Strong focus on **real-time subscriber data**, fraud prevention, and embedded finance services

## Radar Structure

The radar is divided into four quadrants:
- **Techniques**
- **Platforms**
- **Tools**
- **Languages & Frameworks**

Each item is placed in one of four rings:
- **Adopt** – Safe default choice
- **Trial** – Worth trying on real projects
- **Assess** – Worth exploring / spiking
- **Hold** – Proceed with caution

---

## Summary by Ring

### Adopt (Use as default)
- Continuous Compliance
- Using GenAI to understand legacy codebases
- Curated shared instructions for software teams
- ClickHouse
- Fastify
- LangGraph
- vLLM
- Pydantic

These represent our current recommended standards.

### Trial (Recommended for new projects)
- Structured output from LLMs
- Model Context Protocol (MCP)
- Delta Sharing
- Self-serve UI prototyping with GenAI
- Hybrid AI + traditional code migration approaches
- NeMo Guardrails

Promising technologies with manageable risk.

### Assess (Explore & Spike)
- Context engineering
- On-device information retrieval
- Toxic flow analysis for AI
- Small language models (SLMs)
- Team of coding agents
- SAIF (Secure AI Framework)
- Several edge and multi-agent technologies

We are actively evaluating these before broader adoption.

### Hold (Use with extreme caution)
- AI-accelerated shadow IT
- Complacency with AI-generated code
- Naive API-to-MCP conversion
- Standalone data engineering teams
- Text to SQL (unsupervised)

These carry significant regulatory, security, or architectural risks.

---

## Strategic Recommendations

1. **Prioritise Continuous Compliance** and secure AI practices across all delivery teams.
2. Aggressively use **GenAI to understand legacy systems** (OSS/BSS and core banking), but remain cautious when generating new financial or network logic.
3. Invest in **real-time analytics** (ClickHouse) and **agent orchestration** (LangGraph).
4. Build strong governance, observability, and security controls around any agentic or MCP-based implementations.

## How to View the Interactive Radar

Visit the live radar here:  
**[Insert Radar Link]** *(e.g. ThoughtWorks Build Your Own Radar link)*

## Maintenance

- **Owner**: Technology Strategy & Architecture Team
- **Update Frequency**: Quarterly (March, June, September, December)
- **Feedback**: Please raise issues or suggestions via [GitHub Issues](link)

---

**Last Updated**: April 2026  
**Version**: 2026.1

---

*“Balancing innovation with responsibility in South Africa’s digital financial and telecom ecosystem.”*
