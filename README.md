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

# Skills vs. Tools, MCP, and Subagents

These components can be combined to create powerful agentic workflows. Each serves a different purpose, but they complement one another.

## 1. Skills vs. Tools

- **Skills:** Provide specialized knowledge, domain expertise, instructions, and repeatable workflows that teach an agent how to perform a task.
- **Tools:** Provide the actual capabilities and actions an agent can execute.

We can think of skills as the **blueprint** and tools as the actual instruments used to carry out the work.

For example, a skill could teach an agent how to build a bookshelf, while the tools provide the hammer, saw, and nails.

Skills can also contain scripts that can be executed when needed, making them similar to tools on demand. The agent uses its available execution capabilities (e.g., Bash) to execute these scripts.

Tools can be:
- Built into the agentic ecosystem.
- Custom-developed.
- Provided through MCP servers.

An important distinction is that tool definitions are made available to the model so it knows which actions it can perform, whereas skills use progressive disclosure to load their instructions only when needed.

## 2. Skills vs. MCP

**Model Context Protocol (MCP)** connects agents to external systems, data, and capabilities.

For example:
- External databases.
- Google Drive.
- GitHub.
- External APIs.

MCP can expose tools, resources, and prompts to the agent.

Skills, on the other hand, provide the instructions and expertise needed to use these capabilities effectively.

A skill can leverage tools provided through MCP to retrieve external data and explain how to process, analyze, or transform that data.

Think of MCP as providing the underlying capabilities and access to external systems, while skills provide the instructions for combining those capabilities into repeatable workflows.

## 3. Subagents

A subagent is an independent agent spawned by a parent agent to handle a delegated task.

Subagents provide several benefits:

- **Context isolation:** Each subagent operates with its own context, reducing the amount of information that needs to occupy the parent agent's context window.
- **Parallelization:** Multiple subagents can work on independent tasks simultaneously.
- **Fine-grained permissions:** Subagents can have restricted tool access and specific capabilities.
- **Specialization:** Subagents can be configured for particular tasks.

Subagents can also access specific skills, allowing them to leverage the same domain expertise and workflows as the main agent.

For example, we could have a specialized Code Reviewer subagent whose responsibility is to analyze a codebase and review its implementation. It could leverage a code-review skill that specifies exactly how we or our company perform code reviews.

## 4. How They Work Together

Consider a Customer Insight Analyzer.

We could have a main agent responsible for orchestrating the workflow, with the following components:

- **MCP:** Connects to external systems and retrieves customer interviews, surveys, and other relevant data.
- **Subagents:** Analyze different interviews or surveys independently and in parallel, then report their findings to the main agent.
- **Skills:** Provide the instructions and methodology for categorizing feedback, analyzing interviews, summarizing findings, and producing consistent reports.
- **Tools:** Provide the actual capabilities required to retrieve, process, analyze, and manipulate the data.

The main agent coordinates everything, delegates tasks when necessary, and combines the results.

## 5. Context Management

All these components help us manage the context window more efficiently.

- **Skills:** Use progressive disclosure to avoid loading all instructions and resources upfront.
- **MCP:** Provides access to external systems and data without requiring all external data to be included in the initial context.
- **Subagents:** Isolate tasks in separate contexts, reducing the information that needs to occupy the parent agent's context window.

The goal is to be intentional about what information and capabilities are loaded, when they are loaded, and where the work is performed.

## Summary

| Component | Main Purpose |
|---|---|
| Skills | Specialized knowledge, instructions, and repeatable workflows |
| Tools | Actions and capabilities available to the agent |
| MCP | Protocol for connecting agents to external systems, data, and capabilities |
| Subagents | Independent task execution, delegation, and parallelization |

**Mental model:**

- Skills = **How to do something.**
- Tools = **What actions you can perform.**
- MCP = **How you connect to external capabilities and data.**
- Subagents = **Who performs an independently delegated task.**

These components are complementary rather than mutually exclusive. A subagent can use skills and tools, including those exposed through MCP, to accomplish its delegated task.

# Creating Skills (Claude)

## Built-in Skills

Claude provides several prebuilt skills for common tasks, including:
- PDF creation and processing.
- Word document creation.
- Excel spreadsheet creation and manipulation.
- PowerPoint presentation generation.

These skills are available in Claude.ai and can be used automatically when relevant, provided the required capabilities are enabled.

Other example skills are also available and can be toggled on or off.

**Note:** The prebuilt document skills are not available as built-in skills in Claude Code, although custom skills are supported.

### Skill Creator

Anthropic also provides a `skill-creator` skill, which contains detailed instructions, references, and Python scripts that help Claude create, modify, validate, and evaluate skills.

It essentially teaches Claude how to build and improve other skills.

It can be installed separately from Anthropic's skills repository.

## MCP Connections

Claude supports MCP servers for connecting to external systems, data, and tools.

You can:
- Use existing MCP connections.
- Connect additional remote MCP servers.
- Configure locally developed MCP servers.

This allows Claude to access external capabilities and data sources when needed.

## Skill Structure

Every skill must contain a `SKILL.md` file, which consists of two main parts:

1. YAML frontmatter containing metadata.
2. Markdown body containing the actual instructions.

The skill must be stored inside a directory whose name matches the skill's `name`.

### 1. YAML Frontmatter

The two required fields are:

- **name:** The skill identifier.
- **description:** Describes what the skill does and when it should be used. This is particularly important because the agent uses it to determine when the skill is relevant.

Example:

```yaml
---
name: code-review
description: >
  Review code for bugs, security vulnerabilities,
  performance issues, and maintainability.
  Use when reviewing pull requests or analyzing
  existing code.
---
```

#### Naming Rules

- Must contain only lowercase letters, numbers, and hyphens.
- Must not start or end with a hyphen.
- Must not contain consecutive hyphens.
- Maximum length: 64 characters.
- Must match the skill directory name.

#### Description Rules

- Must not be empty.
- Maximum length: 1024 characters.
- Should describe both what the skill does and when to use it.
- Should be specific enough to help the agent identify relevant tasks.

#### Optional Frontmatter Fields

All frontmatter fields are written in YAML format.

| Field | Description |
|---|---|
| `license` | Specifies the license governing the skill or references a bundled license file. |
| `metadata` | Allows additional custom key-value metadata, such as author, version, or category. |
| `compatibility` | Specifies environment requirements, such as required tools, dependencies, or network access. |
| `allowed-tools` | Specifies tools that the skill is allowed to use without additional approval. Support varies across agent implementations. |

Example:

```yaml
---
name: code-review
description: Review code for bugs and maintainability.
license: MIT
compatibility: Requires Python 3.12 and Git.
metadata:
  author: example
  version: "1.0"
allowed-tools: Bash(git:*) Read
---
```

### 2. Markdown Body

The body contains the actual instructions and workflow.

It should ideally include:

- **Inputs:** What information, files, or parameters the skill expects.
- **Outputs:** What the skill should produce.
- **Workflow:** The steps the agent should follow.
- **Examples:** Examples of expected inputs and outputs.
- **Constraints:** Important rules and limitations.

There is no strict format requirement for the Markdown body. Structure it according to the complexity and requirements of the skill.

## Additional Resources

A skill can include additional directories alongside `SKILL.md`:

```text
skill-name/
│
├── SKILL.md
│
├── scripts/
│   ├── process.py
│   └── validate.py
│
├── references/
│   ├── api-documentation.md
│   └── guidelines.md
│
└── assets/
    ├── template.docx
    ├── logo.png
    └── schema.json
```

### Scripts

Scripts contain executable code that the agent can run when needed.

Guidelines:
- Clearly specify whether a script is mandatory for the workflow or optional.
- Document what the script does and how to execute it.
- Document its dependencies and environment requirements.
- Explain expected inputs and outputs.
- Implement proper error handling and meaningful error messages.
- Prefer scripts for repetitive or deterministic operations where reliability is important.

Scripts can be executed without loading their entire source code into the model's context.

### Assets

Assets contain supporting files needed by the skill.

Examples include:
- Templates.
- Logos and icons.
- Fonts and images.
- Data files and schemas.

### References

References contain additional documentation and domain knowledge that the agent can load when needed.

Guidelines:
- Keep references focused and relevant.
- Reference them explicitly from `SKILL.md`, explaining when the agent should read them.
- Avoid unnecessary nested directories. Prefer keeping reference files directly inside the `references/` directory (one level deep).
- For large reference files (over 300 lines), consider including a table of contents.
- Move detailed documentation into references rather than unnecessarily increasing the size of `SKILL.md`.

## General Best Practices

- **Keep SKILL.md concise:** Ideally, keep it under 500 lines. Move detailed instructions and documentation into references.
- **Use forward slashes:** Always use `/` in file paths, even on Windows, to maintain portability.
- **Consistent terminology:** Use the same terms throughout the skill to avoid confusing the agent.
- **Be concise:** Avoid unnecessary explanations and include only information that helps the agent perform the task.
- **Break down complex workflows:** Divide complicated workflows into clear, sequential steps.
- **Separate complex instructions:** If a workflow becomes too complicated, move its detailed instructions into separate reference files or scripts.

## Degrees of Freedom

The degree of freedom determines how specifically the agent is instructed to perform a task.

Choose the appropriate level based on the task's complexity, fragility, and variability.

### High Freedom
- Use natural-language instructions and general guidelines.
- Appropriate when multiple approaches are valid and the agent needs to make decisions based on context.
- Example: Reviewing code and suggesting improvements.

### Medium Freedom
- Use pseudocode, structured instructions, or scripts with configurable parameters.
- Appropriate when a preferred approach exists but some variation is acceptable.
- Example: Generating reports using a predefined structure with configurable sections.

### Low Freedom
- Use precise instructions, specific scripts, and very limited parameters.
- Appropriate when operations are fragile, error-prone, or require consistent execution.
- Example: Performing database migrations in a specific sequence.

**The main idea:** Match the level of freedom to the task. Don't unnecessarily restrict tasks that allow multiple valid approaches, but provide precise instructions when mistakes are costly or consistency is critical.

## Skill Testing and Evaluation

Skill testing is similar to software testing, but instead of testing only individual functions, we evaluate whether an agent follows the skill's instructions and produces the expected results.

### 1. Define Test Cases

A test case describes a scenario in which the skill should be used.

Each test case contains:

- **Input:** The user query and any provided files.
- **Expected behavior:** The steps the agent should follow.
- **Assertions:** Conditions used to determine whether the execution was successful.

Test cases can be documented in a Markdown file (`test-cases.md`), with input files stored separately.

Example:

**Input:**
"Generate 10 multiple-choice questions from chapter 2 and save them as Markdown."

**Expected behavior:**
1. Read the correct chapter.
2. Extract its learning objectives.
3. Generate 10 multiple-choice questions.
4. Follow the skill's question-generation guidelines.
5. Use the Markdown template.
6. Save the output in the correct directory.

**Assertions:**
- Output file exists.
- File has a `.md` extension.
- Exactly 10 questions were generated.
- Questions follow the expected structure.
- Questions are relevant to chapter 2.
- Output follows the required template.

Create multiple test cases to cover different scenarios, input formats, output formats, and edge cases.

### 2. Execute the Test Cases

For each test case:

1. Start an agent with the skill available.
2. Provide the test input and user query.
3. Allow the agent to execute its workflow using the available tools.
4. Collect its execution trace and generated outputs.
5. Compare the actual behavior against the expected behavior.

The execution trace can reveal:
- Which files the agent read.
- Which tools/scripts it invoked.
- The order of execution.
- The arguments passed to tools.
- Whether it followed the intended workflow.

### 3. Evaluate the Results

There are several ways to evaluate the execution:

| Evaluation method | Example |
|---|---|
| Assertions | Exactly 10 questions were generated. |
| Execution-trace checks | The correct PDF extraction script was invoked. |
| Output validation | The generated LaTeX compiles successfully. |
| Human evaluation | Are the questions educationally useful? |
| LLM-as-a-judge | Does the generated content satisfy a predefined quality rubric? |

Not every requirement can be checked programmatically. Content quality, relevance, and usefulness may require human evaluation or an LLM judge.

### 4. Improve and Retest

If a test fails, investigate the cause and improve the skill instructions, supporting scripts, or workflow.

Run the test suite again to verify that the issue is fixed and that the changes haven't broken previously working scenarios.

### 5. Testing Levels

There are two important testing levels:

- **Script unit tests:** Test individual scripts/functions independently to ensure they work correctly.
- **Skill workflow tests:** Test whether the agent follows the skill instructions, selects and executes the appropriate tools, and produces the expected results.

For example, a Markdown-to-PDF script can pass its unit tests, while the agent using it might still fail to invoke it when PDF output is requested.

### Main Takeaway

A test case describes what should happen, while an evaluation harness executes the test, collects the execution traces and outputs, and determines whether the expected behavior was achieved.

The goal is to evaluate the complete agent workflow, not just whether the `SKILL.md` instructions are well-written.
