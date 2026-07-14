# The Approach

## The moat isn't "knowing AI." It's knowing QA.

Every SDET and automation engineer is being told to "add AI to their skillset" right now. That advice is mostly generic — LangChain tutorials, prompt engineering courses, a chatbot demo. It produces a sea of engineers who can call an LLM API, and almost none who can tell you whether the LLM's output is *trustworthy enough to gate a release on*.

That second question — is this signal good enough to act on — is a QA question. It's the same instinct that has always separated good testers from people who just run test cases: knowing what "passing" actually proves, where the blind spots are, and what failure modes are being silently accepted.

AI-Native QA treats that instinct as the differentiator, and AI as the new toolset it gets applied through:

- **Domain expertise decides what to build.** Years of triaging flaky tests, reading logs under pressure, and knowing which failures are noise vs. signal — that's what tells you an AI log analysis engine needs to distinguish "known-flaky" from "new-regression," not just cluster errors.
- **AI expertise decides how to build it.** LLMs, agent frameworks, and RAG pipelines are the implementation layer — powerful, but directionless without QA judgment steering them.
- **The two together are rare.** Generic AI engineers don't have the QA instincts. QA engineers who stop at "AI is scary/hype" don't build the tools. The overlap is small and valuable.

## What this rules out

- Chasing an AI Engineer / MLOps title from scratch — that's a crowded lane with a large existing talent pool and no natural use for years of accumulated QA context.
- Treating AI tools as a novelty layer on top of unchanged testing practices (an LLM that writes test cases nobody reviews for coverage gaps isn't AI-Native QA, it's a faster way to generate bad tests).

## What this looks like in practice

Concretely, it means every system in the [portfolio](portfolio.md) is scoped around a real QA pain point first — self-healing locators, defect triage, release risk — and only then built with the appropriate AI stack (LangChain, AutoGen, LangGraph, RAG via Ollama/ChromaDB, or a cloud LLM API), architected with the same rigor a good automation framework would demand: Docker, CI/CD, observability, and test reports, not just a notebook that ran once.
