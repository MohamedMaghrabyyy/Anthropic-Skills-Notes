# Anthropic-Skills-Notes
Notes on Anthropic's skills course on deeplearning.ai

# Skills

When an agent acquires a new set of knowledge, procedures, or capabilities that it is likely to reuse across multiple tasks, it's better to package them into a **Skill** rather than repeatedly providing the same instructions in the context.

A skill is a reusable package of instructions and resources that teaches an agent how to perform a particular task.

Formal definition: Agent skill is a lightweight, open format for extending AI agent capabilities.

## How Does It Work?

1. Each skill is stored in its own directory.
2. The directory contains a `SKILL.md` file, which defines the skill's name, description, instructions, workflow, and expected output format.
3. Only the skill's name and description are initially provided to the agent.
4. When the agent encounters a task that matches the skill's description, it can load the full `SKILL.md` file into its context.
5. The skill can also contain additional reference files, scripts, and other resources that the agent can access when needed.

## Directory Structure

For example, imagine we want to create a skill that teaches an agent how to perform RAG evaluations.

```text
rag-evaluation/
│
├── SKILL.md
│
├── references/
│   ├── ragas-metrics.md
│   ├── deepeval-metrics.md
│   └── evaluation-examples.md
│
└── scripts/
    └── evaluate.py
```

- **SKILL.md:** Contains the core instructions and tells the agent how and when to use the skill.
- **references/:** Contains additional knowledge that the agent can load when necessary, rather than placing everything inside the main instruction file.
- **scripts/:** Contains reusable executable code that helps perform the task.

## SKILL.md Structure

Every `SKILL.md` starts with YAML frontmatter containing the skill's name and description.

Example:

```yaml
---
name: rag-evaluation
description: >
  Evaluate RAG pipelines using metrics such as
  faithfulness, answer relevancy, context precision,
  and context recall. Use when testing, benchmarking,
  or improving a RAG system.
---
```

After the YAML frontmatter comes the actual skill content.

For example:

```markdown
# RAG Evaluation

## Instructions

1. Identify the RAG pipeline being evaluated.
2. Identify the evaluation dataset.
3. Determine which metrics are relevant.
4. Configure the evaluation framework.
5. Run the evaluation.
6. Analyze the results and identify weaknesses.

## Available References

- references/ragas-metrics.md
- references/deepeval-metrics.md

## Output Format

Provide:
- Evaluation methodology
- Selected metrics
- Evaluation results
- Identified weaknesses
- Recommended improvements
```

## Important Design Considerations

- **Keep the description informative:** It determines when the agent should consider loading the skill.
- **Keep SKILL.md focused:** Put detailed knowledge into reference files instead of overwhelming the main instruction file.
- **Progressive disclosure:** Load only the information needed for the current task. The agent doesn't need to load every reference file immediately.
- **Reusability:** A skill should encapsulate a repeatable workflow or capability that can be reused across different tasks.

**The main idea:** Skills allow agents to extend their capabilities in a modular way, without permanently occupying their context window with every instruction and piece of knowledge they might need.
