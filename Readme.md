<p align="center">
  <img src="./assets/banner.svg" alt="SkillOS — three stacked cards representing reusable instructions for AI agents" width="100%">
</p>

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

## Getting Started

### Choose a skill

Open any of these files in your browser. To use a skill with an AI agent, attach the file or paste its contents into the conversation, then add your request.

- **[Applied Mathematical Thinking](./skills/Mathematics/applied_mathematical_thinking.md)** — Build a model from measurements and constraints, then test its predictions.
- **[Python Review and Debugging](./.codex/skills/python-review-debug.md)** — Trace a failing test or unexpected result to its cause and verify the fix.
- **[Research Synthesizer](./skills/research_synthesizer.md)** — Separate a paper’s evidence from its assumptions and explain the main idea with a working example.
- **[GitReadme](./skills/gitreadme/skill.md)** — Write a README and check its setup instructions, examples, and links against the repository.

### Get a local copy

With Git installed, run these commands from the directory where you want to keep SkillOS. The last command lists the skills, including the Python guide in `.codex/skills/`.

```bash
git clone https://github.com/Manohar-krishna/SkillOS.git
cd SkillOS
git ls-files -- 'skills/*.md' '.codex/skills/*.md'
```

**Setup verification:** On macOS with Git 2.50.1, these commands cloned the repository and listed all four skills.

---

## Usage Examples

### Estimate when a queue will clear

Start with **Applied Mathematical Thinking** and ask how staffing affects the wait.

> A queue starts with 120 jobs. Eight new jobs arrive each minute. Three workers each finish four jobs per minute. Assume steady rates. When will the queue empty? What changes if only two workers are available?

Three workers finish 12 jobs per minute. After accounting for arrivals, the queue shrinks by 4 jobs per minute and empties in **30 minutes**. Two workers only keep pace with arrivals, so the backlog stays at 120.

### Check the Python implementation

Use the estimate as a test case for **Python Review and Debugging**.

> This function says the queue will clear in 10 minutes. I expected 30. Explain why, suggest a minimal fix, and test both staffing levels. Return `None` if the queue cannot empty.

```python
def minutes_to_clear(
    backlog, arrivals, workers, rate
):
    return backlog / (workers * rate)

minutes_to_clear(120, 8, 3, 4)
```

The function ignores incoming jobs. For a nonempty queue, divide the backlog by `workers * rate - arrivals` only when that rate is positive. The corrected function should pass both checks.

```python
assert minutes_to_clear(120, 8, 3, 4) == 30
assert minutes_to_clear(120, 8, 2, 4) is None
```

---

## Configuration

SkillOS requires no packages, environment variables, or API keys. Each skill starts with a `name` and `description` that tell you when to use it.

For automatic skill discovery, follow your agent’s directory and filename conventions. The paths in this repository work for manual use.

**GitReadme** references a template, a banner generator, and a validator. This repository includes only the instructions for that skill.

---

## Contributing and License

### Contributing

Pull requests are welcome for new skills, improvements to existing skills, and documentation fixes.

1. Fork the repository, clone your fork, and create a branch with `git checkout -b skill/my-new-skill`.
2. Keep each skill focused on one task. Include a `name`, a `description`, clear steps, and an example a reviewer can try.
3. Try the example and one edge case. Stage your changes, then check for whitespace errors and review the patch from the repository root.

   ```bash
   git diff --cached --check
   git diff --cached
   ```

4. Open a pull request explaining what changed and why. Include the input and expected result. For the queue example, show what happens with two workers instead of three.

---

### License

SkillOS uses the [MIT License](https://opensource.org/license/mit). You may use, modify, distribute, and sell the material. Keep the copyright and permission notices with every copy or substantial portion you share.

The authors and copyright holders provide the material as is, without warranty, and disclaim liability for claims or damages arising from its use.
