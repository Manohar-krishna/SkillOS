<h1 align="center">SkillOS</h1>

<p align="center">
  <strong>A modular skill system for building, organizing, and reusing knowledge, workflows, and capabilities across programming, AI, problem-solving, and intelligent agents.</strong>
</p>

<p align="center">
  <a href="https://github.com/Manohar-krishna/SkillOS.git">
    <img src="https://img.shields.io/badge/github-repo-blue?logo=github&style=flat-square" alt="GitHub Repository" />
  </a>
  <a href="#installation">
    <img src="https://img.shields.io/badge/setup-30s-brightgreen?style=flat-square" alt="30s Setup" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT License" />
  </a>
  <a href="#contributing">
    <img src="https://img.shields.io/badge/PRs-welcome-orange?style=flat-square" alt="PRs Welcome" />
  </a>
</p>


---

## What Is SkillOS?

SkillOS is an open, composable framework for capturing reusable **skills** — structured units of knowledge, workflows, and capabilities — that can be mixed, matched, and shared across projects, teams, and AI agents.

Think of it as an **operating system for expertise**: instead of scattering tribal knowledge across wikis, READMEs, and Slack threads, SkillOS gives every skill a consistent shape so humans _and_ machines can discover, invoke, and extend them.

### Why SkillOS?

| Problem | SkillOS Solution |
|---|---|
| Knowledge is scattered across docs, wikis, and people's heads | Every skill lives in a structured, discoverable directory |
| Workflows are reinvented from scratch each time | Composable skills can be chained into pipelines |
| AI agents lack domain-specific context | Skills provide rich, structured context agents can consume |
| Onboarding new team members takes weeks | Skills encode "how we do things here" as living documents |
| Best practices drift and become outdated | Skills are versioned, reviewable, and community-maintained |

---

## Skill Categories

### 🖥️ Programming

Skills for writing, reviewing, testing, and shipping production-quality code.

| Skill | Description |
|---|---|
| `code-review` | Conduct thorough, actionable code reviews |
| `debugging` | Systematic bug diagnosis with binary search & mutation testing |
| `refactoring` | Safe, incremental refactoring strategies |
| `tdd` | Test-driven development workflows |
| `architecture` | Design & evolve codebase architecture |

### 🤖 AI

Skills for building, evaluating, and deploying AI systems.

| Skill | Description |
|---|---|
| `prompt-engineering` | Craft effective prompts for LLMs |
| `agent-design` | Design autonomous agent architectures |
| `model-evaluation` | Benchmark & compare model performance |
| `rag-patterns` | Retrieval-augmented generation patterns |

### 🧠 Problem-Solving

Structured frameworks for thinking clearly and making decisions.

| Skill | Description |
|---|---|
| `root-cause-analysis` | Find the real cause, not just symptoms |
| `decision-frameworks` | Structured approaches to tough choices |
| `research` | Deep-dive research with source validation |
| `brainstorming` | Divergent thinking & idea generation |

### 🕹️ Agents

Capabilities for building and orchestrating intelligent agents.

| Skill | Description |
|---|---|
| `planning` | Multi-step task decomposition & planning |
| `tool-use` | Teach agents to select & use tools effectively |
| `memory-management` | Context windows, retrieval, and long-term memory |
| `multi-agent-coordination` | Orchestrate multiple agents on shared tasks |

### 🔄 Workflows

End-to-end workflows that compose multiple skills.

| Skill | Description |
|---|---|
| `spec-to-code` | From specification → implementation → tests |
| `triage` | Issue intake, labeling, and prioritization |
| `retrospective` | Learn from what went well and what didn't |

---

## Installation

### Quick Install (30 seconds)

Clone the repo and symlink skills into your project's `.agents/skills/` directory:

```bash
git clone https://github.com/Manohar-krishna/SkillOS.git
./scripts/install-skills.sh --target /path/to/your/project
```

### Manual Install

Copy individual skill directories into your project:

```bash
# Copy a single skill
cp -r skills/programming/tdd /path/to/your/project/.agents/skills/

# Copy an entire category
cp -r skills/ai /path/to/your/project/.agents/skills/
```

### Agent-Specific Setup

<details>
<summary><strong>Claude Code</strong></summary>

Place skills in your project's `.agents/skills/` directory. Claude will automatically discover and use `SKILL.md` files.

```bash
cp -r skills/ /path/to/your/project/.agents/skills/
```

</details>

<details>
<summary><strong>GitHub Copilot</strong></summary>

Add skills to your `.github/copilot-instructions/` or reference them from your workspace settings:

```bash
cp -r skills/ /path/to/your/project/.github/copilot-skills/
```

</details>

<details>
<summary><strong>Gemini CLI / Antigravity</strong></summary>

Install skills into your global or workspace config:

```bash
cp -r skills/ ~/.gemini/config/skills/
# or workspace-level:
cp -r skills/ /path/to/your/project/.agents/skills/
```

</details>

<details>
<summary><strong>Any Other Agent</strong></summary>

SkillOS skills are plain markdown — they work with any agent that reads structured files. Point your agent's context configuration at the `skills/` directory.

</details>

---

## Usage

### Invoke a Skill

In your AI agent (Claude, Copilot, Gemini, etc.), reference a skill by name:

```
/code-review          # Run the code review skill
/tdd                  # Start a TDD workflow
/research <topic>     # Deep-dive research on a topic
/debug                # Systematic bug diagnosis
```

### Compose Skills into Pipelines

Chain skills together for end-to-end workflows:

```
/research "auth patterns" → /architecture → /tdd → /code-review → /pr
```

### Browse Available Skills

```bash
./scripts/list-skills.sh
```

Output:

```
📂 programming/
   ├── code-review       Conduct thorough, actionable code reviews
   ├── debugging         Systematic bug diagnosis
   ├── refactoring       Safe, incremental refactoring strategies
   ├── tdd               Test-driven development workflows
   └── architecture      Design & evolve codebase architecture
📂 ai/
   ├── prompt-engineering   Craft effective prompts for LLMs
   ├── agent-design         Design autonomous agent architectures
   ...
```

---

## Creating a New Skill

1. **Start from the template:**

   ```bash
   cp -r templates/SKILL.template.md skills/<category>/<skill-name>/SKILL.md
   ```

2. **Fill in the frontmatter** (name, category, description, tags).

3. **Write the skill body** — purpose, process, checklist, anti-patterns, examples.

4. **Add optional assets** — scripts, examples, agent configs.

5. **Validate your skill:**

   ```bash
   ./scripts/validate-skills.sh
   ```

### Skill Writing Guidelines

- **Be specific**: Vague instructions produce vague results. Spell out exact steps.
- **Include anti-patterns**: What _not_ to do is as valuable as what to do.
- **Add real examples**: Concrete before/after examples beat abstract advice.
- **Keep skills atomic**: One skill = one well-defined capability. Compose for complexity.
- **Version your skills**: Use semantic versioning in the frontmatter.

---

## Contributing

Contributions are welcome! Whether it's a new skill, a refinement to an existing one, or a fix to the docs — every improvement helps.

### How to Contribute

1. **Fork** the repo
2. **Create a branch**: `git checkout -b skill/my-new-skill`
3. **Add or modify** skills following the [writing guidelines](#skill-writing-guidelines)
4. **Validate**: `./scripts/validate-skills.sh`
5. **Submit a PR** with a clear description of what the skill does and why it's useful

---

## License

[MIT](LICENSE) — use these skills freely. Attribution appreciated but not required.

---

<p align="center">
  <sub>Built with ❤️ for engineers who believe knowledge should be modular, composable, and open.</sub>
</p>
