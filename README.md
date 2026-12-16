## Sasidhar Hari

**Test and validation engineer building agentic AI the way vehicles get released: golden sets, test benches, release gates.**

Ten years building HIL/SIL benches and the release gates vehicle software passes through, at Ford, Scout Motors and GM, with a patent in ML-based CAN decoding. Now I apply the same discipline to AI agents. Every project below is scored against a golden set, and every number is measured and reproducible from the repo.

### Projects

| Skill | Project | Measured result |
|---|---|---|
| **Agentic AI** | [ai-qa-agent](https://github.com/simplyfai-tech/ai-qa-agent): an LLM test engineer that runs the release gate on a web app ([live demo shop](https://simplyfai-tech.github.io/ai-qa-agent/)) | Found **10/10** injected bugs with **0 false alarms** in 3 of 3 runs, in 9–10 findings. The rule-based scanner also finds 10/10, buried in 36 findings. **Under 1¢** per run. |
| **Multi-agent orchestration** | [regression-crew](https://github.com/simplyfai-tech/regression-crew): a LangGraph crew that turns fixed bugs into regression tests, proven fail-to-pass on a test bench | **7/12** real cantools bugs vs **3/12** for a single agent. The whole gain came from the bench-feedback retry loop, not from the extra agents. |
| **MCP server and client** | [secure-gmail-mcp-server](https://github.com/simplyfai-tech/secure-gmail-mcp-server): a least-privilege Gmail MCP server (read and draft only) plus an MCP client agent | 5 tools and no send/delete/forward by design; a 20-case prompt-injection red-team suite with an automated scorer |
| **Golden evals** | [evalgate](https://github.com/simplyfai-tech/evalgate): a release gate for AI systems (CLI + GitHub Action) | Blocks a retrieval change that **raised the average** but broke 2 golden questions. Shows that 12 cases can't yet prove the crew's 3 → 7 gain (p = 0.125). |
| **RAG** | [failure-knowledge-copilot](https://github.com/simplyfai-tech/failure-knowledge-copilot): an eval-driven copilot over 1,632 NHTSA and FDA recalls | **hit@5 0.94**, hit@1 0.91 on production models. Plain hybrid search scored *below* dense alone; the reranker fixed it. |
| **Cloud and AI security** | [agent-blast-radius](https://github.com/simplyfai-tech/agent-blast-radius): what can a compromised AI agent identity reach in Azure? ([live report](https://simplyfai-tech.github.io/agent-blast-radius/)) | Finds a one-hop path from agent to subscription Owner. Least privilege cuts the blast-radius score **44 → 4** and posture findings **27 → 0**. Built while preparing for SC-500. |

### How I build

- **Golden set first.** If the baseline aces the eval, the eval is too easy. I found that out the hard way and rewrote it.
- **A deterministic check outranks the model.** A bench, a scorer or a policy has the final say, never an LLM approving itself.
- **Least privilege for agents.** Read and draft, not send. Scoped roles, not Contributor "for now".
- **Observable by default.** Every model call is traced to Langfuse, so any run can be replayed step by step.
- **Cheapest model that passes the gate.** Most of these results come from Claude Haiku via OpenRouter, for cents.

**Stack:** Python · LangGraph · n8n · Model Context Protocol · Claude / OpenRouter · Langfuse · Postgres + pgvector · Azure (Entra ID, Key Vault, Defender, Sentinel, Azure Policy) · GitHub Actions

[LinkedIn](https://www.linkedin.com/in/sasidharhari)
