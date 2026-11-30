# Metaphor-First Naming

Metaphor-First Naming is a Codex skill for creating Chinese and English brand names. It describes what your product does as a series of actions, looks for a real-world process that behaves similarly, and draws names from that process. Each name pair shares a metaphor and should sound natural in both languages.

## Who it's for

Use this skill if you're a founder, product manager, designer, or engineer naming a product, platform, internal tool, or project. It is especially useful when you want a bilingual brand name that people can say and remember easily, or when you need the brand to work as a command or package name.

## Install in Codex

1. Clone the repository.

   ```bash
   git clone https://github.com/OptimusYang/Tim-SKILLS.git
   ```

2. Copy the entire `metaphor-first-naming` folder into `~/.agents/skills/`. The skill file should now be at `~/.agents/skills/metaphor-first-naming/SKILL.md`. On Windows, `~` refers to your user home directory.
3. Start a Codex chat and enter `$metaphor-first-naming` with your naming brief. If the skill does not appear, restart Codex.

## Use it

Describe what goes into your product, what changes, where people make decisions, and what comes out. Include your audience, the tone you want, and any requirements for pronunciation, length, or command-line use.

```text
Use $metaphor-first-naming to name an incident review tool in Chinese and English.
It collects reports from multiple teams, merges duplicates, and retains each source.
Reviewers add their judgments, then the tool publishes a report with links to the evidence.
The audience is engineering teams. Both names should be short and easy to say.
Give me a shortlist, explain how each metaphor fits the workflow, and recommend one pair.
```

Expect a shortlist of Chinese and English name pairs, an explanation of how each metaphor maps to the product, and a recommendation. Where relevant, the skill explains Chinese homophones or near-homophones, suggests an abbreviation, and flags naming risks. After choosing a pair, you can ask it for a command or package name. You can request separate availability checks for trademarks, domains, repositories, and package names.

[Read the full skill instructions](SKILL.md)
