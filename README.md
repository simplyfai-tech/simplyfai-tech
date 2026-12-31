## Sasidhar Hari

**I make AI systems simple to understand and safe to ship.**

For ten years I decided whether vehicle software was ready to ship: I built the test benches and release gates it had to pass at Ford, Scout Motors and GM, and hold a patent in ML-based CAN decoding. Now I test AI agents the same way. Every project below explains itself in plain English first, and every number in it was measured and can be reproduced from the repo.

### Projects

| What it does, simply | Project | What we measured |
|---|---|---|
| **Agentic AI:** an AI that checks a website update for bugs before it goes live | [ai-test-engineer](https://github.com/simplyfai-tech/ai-test-engineer) · [demo shop](https://simplyfai-tech.github.io/ai-test-engineer/) | Found all **10 hidden bugs** with **0 false alarms** in every scored run. A rule-based checker found them too, buried in 36 alerts. 1 to 2 cents per run. |
| **Multi-agent:** a team of AI agents that turns every fixed bug into a test, so it can't come back | [bug-to-test-agents](https://github.com/simplyfai-tech/bug-to-test-agents) | Proven tests for **7 of 12** real bugs, against 3 for a single AI call. The gain came from retrying with the checker's feedback. |
| **MCP:** lets an AI read a Gmail inbox and draft replies, with no tool to send, delete or forward | [Least-Privilege Gmail MCP Server](https://github.com/simplyfai-tech/gmail-mcp-least-privilege) | **All 14 attacks blocked** and **0 false alarms** in each of 3 runs (20 test emails, simulated mailbox). |
| **Evals:** a checkpoint that decides whether an AI change is safe to ship | [ai-release-gate](https://github.com/simplyfai-tech/ai-release-gate) | Blocks a change that **raised the average** but broke 2 questions that used to work. |
| **RAG:** ask safety recalls (cars and medical devices) a question, get an answer with sources | [recall-radar](https://github.com/simplyfai-tech/recall-radar) | The right recall is in the top 5 for **94%** of test questions. |
| **Security:** shows how much damage a hijacked AI agent could do in Azure, then shrinks it | [azure-agent-blast-radius](https://github.com/simplyfai-tech/azure-agent-blast-radius) · [live report](https://simplyfai-tech.github.io/azure-agent-blast-radius/) | Blast-radius score **44 → 4**, security findings **27 → 0** (simulated tenant). Built while preparing for SC-500. |

### How I build

- **Test questions first.** Every project has a fixed set of test cases with known answers, hard enough that it can fail.
- **A strict checker beats the AI's own opinion.** A test bench, a scorer or a rule has the final word.
- **Least access that works.** Read and draft, not send. Narrow roles, not admin "for now".
- **Every run is visible.** Each AI call is traced in Langfuse, so any run can be replayed step by step.
- **Cheapest model that passes.** Most results here come from a small Claude model, for cents.

**Tools:** Python · LangGraph · n8n · MCP · Claude via OpenRouter · Langfuse · Postgres + pgvector · Azure security (Entra ID, Key Vault, Defender, Sentinel, Policy) · Docker · GitHub Actions

[LinkedIn](https://www.linkedin.com/in/sasidharhari)
