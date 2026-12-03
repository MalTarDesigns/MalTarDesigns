# Jamal Johnson

I build AI-assisted development workflows and agents, and the tests that keep
them honest. Lead developer, focused on putting LLMs into real engineering
workflows rather than demos.

## What I am working on now

[gated-dev-workflow](https://github.com/MalTarDesigns/gated-dev-workflow), a
Claude Code plugin that takes a ticket or a GitHub issue to a reviewed pull
request without giving the AI full control. It writes a plan and stops for
approval before it touches any code. For a bug it writes a failing test first,
gets a second agent to review the fix, and opens a draft PR with the before and
after test results as proof.

## What I work with

- Claude API, Claude Code plugins, MCP, agent and skill authoring
- LLM evaluation: case design, scoring, model-as-judge
- TypeScript, Python
- Angular, Node

## Projects

- **[agent-evals](https://github.com/MalTarDesigns/agent-evals)**, an evaluation
  harness for LLM agents and skills: it runs a fixed set of cases, scores the
  output, and reports what changed between runs.
- **[ridedesk](https://github.com/MalTarDesigns/ridedesk)**, a booking and AI
  intake system for small service businesses, built with Angular, FastAPI,
  Postgres and Claude.
- **[ai-pdf-chatbot](https://github.com/MalTarDesigns/ai-pdf-chatbot)**,
  a learning project: retrieval-augmented document analysis built with Angular
  and LangChain, using vector embeddings to answer questions against a PDF.
- **[ai-quiz-quest](https://github.com/MalTarDesigns/ai-quiz-quest)**, a CLI that
  generates adaptive multiple-choice quizzes with the Claude SDK, with scoring
  and explanations.
