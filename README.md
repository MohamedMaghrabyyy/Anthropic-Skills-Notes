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

## Why Are Skills Useful?

### 1. Extending Agent Capabilities Through Context

Agents can accomplish much more when provided with the right context and domain expertise, even when equipped with relatively simple tools such as Bash and filesystem access.

Skills provide this expertise in a reusable format.

A trained model might not know how to perform a particular task, or might lack the domain-specific knowledge required to perform it correctly. Providing it with a relevant skill gives it access to the necessary instructions and expertise when needed.

### 2. Repeatable Workflows

LLMs are inherently nondeterministic, meaning the same input doesn't necessarily produce exactly the same output every time.

Skills help establish repeatable workflows by providing explicit instructions, procedures, constraints, and expected output structures.

Although they don't guarantee deterministic execution, they help make the agent's behavior more consistent and predictable.

### 3. Portability

Skills are portable. The same skill can be reused by multiple agents without having to recreate its instructions for each one.

Agent Skills is an open format supported by multiple AI agent products, making it possible to share and reuse skills across compatible tools and environments.

Portability may still depend on the availability of required tools, dependencies, and execution environments.

### 4. Composability

Skills are composable, meaning multiple skills can be used together to accomplish more complex tasks.

For example, an agent might use:
- A code-review skill.
- A testing skill.
- A debugging skill.
- A documentation skill.

Skills can also reference one another when a workflow requires capabilities from multiple domains.

### 5. Progressive Disclosure

Loading every instruction, reference, and resource into the context window from the beginning would unnecessarily increase context usage and cost, contribute to context rot, and increase the risk of context-related failure modes.

Instead, skills use **progressive disclosure**:

1. **Discovery:** Initially, only the skill's name and description are made available to the agent.
2. **Activation:** When a task matches the skill's description, the agent loads the full `SKILL.md` instructions into its context.
3. **Resource access:** Additional references and assets can be accessed when needed.
4. **Execution:** Scripts can be executed through the agent's available environment when required. Their source code doesn't necessarily need to be loaded into the context.

This allows the agent to access a large amount of domain-specific knowledge without having to load everything into its context window upfront.
