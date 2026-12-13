# Kamran Rostami

**Head of ML/AI & Data Science · 12 years in credit risk modeling · New York**

I build machine learning for decisions that carry real risk: credit models that had to survive model validation, and now AI systems that have to earn the same trust. I care whether the decision a model drives is reliable, not just whether a metric went up.

- 🧪 **AI reliability:** statistically sound evaluation of LLMs and agents before they reach production
- 🤖 **AI agents in regulated finance:** measuring and governing what agents do, not just what they say
- 🏦 **Background:** credit risk modeling, model validation, and model risk management in banking and fintech

### Projects

| Project | What it does |
|---|---|
| [**reliable-llm-evals**](https://github.com/CamranRostami/reliable-llm-evals) | Decide whether an LLM or agent change is safe to ship: power analysis, cluster-aware tests, segment checks, and LLM-judge calibration. Shows that a standard test raises false alarms 18-24% of the time on clustered evals, against a nominal 5%. Pure Python, tested, CI on every push. |
| [**agent-reliability-lab**](https://github.com/CamranRostami/agent-reliability-lab) | My agent passed its tests. Will it hold up in production? Measures tool-using agents the way a model validator would: pass^k reliability over repeated trials, seven policy-violation and prompt-injection detectors, replayable audit trails, and an MCP server to test any agent. On a 25-task hard tier, Claude Haiku 5.5 held 88% pass^8 (every miss was over-caution, never a rule break) while Sonnet 5.5 held 100%. |

### How I work

- **Evidence over impressions.** Paired tests, confidence intervals, power analysis, stated limitations.
- **The decision, not just the model.** Most failures happen between the model and the decision it feeds.
- **Governance that keeps pace with AI.** SR 26-2 puts generative and agentic AI outside its scope. The risk is still ours.

### Elsewhere

[LinkedIn](https://www.linkedin.com/in/kamran-rostami)

<sub>Personal projects use public or synthetic data only and are not affiliated with any employer.</sub>
