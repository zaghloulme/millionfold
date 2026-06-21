# Millionfold

**A protocol that forces AI agents to think before they build.**

## The problem

AI agents rush to code. They skip questions. They accept "we've always done it this way" as law. They deliver prototypes that feel complete but collapse in production.

This wastes time, money, and trust.

## What this does

Millionfold is a 12-step checklist. Before an agent writes a single line of code or makes a single recommendation, it must:

1. **Prove the task matters** — is this even one of the top 3 most important problems right now? If not, redirect.
2. **Extract every assumption** — one question at a time, until nothing is left unexamined.
3. **Check if the approach is already dead** — what technology exists today that makes this obsolete?
4. **Name the ceiling** — what's the theoretical best possible outcome? Not "better." The maximum.
5. **Look 20 years ahead** — what will seem absurd about today's decision?
6. **Calculate the gap** — if the current approach is 10x worse than starting fresh, redesign is mandatory. Not optional.
7. **Score confidence** — rate every assumption 0-10. If anything scores below 7, go back.
8. **Stress test** — "Under what conditions would this be wrong?"
9. **Write requirement stories** — nothing unspecified, nothing assumed.
10. **Plan deployment to production** — not a prototype. A shipping plan.
11. **Spawn an auditor** — a fresh agent that assumes everything is wrong and hunts for flaws.
12. **Self-check** — 8 yes/no questions before delivering anything.

If any gate fails, the agent goes back. It does not proceed until it passes.

## The core idea

Most bad work comes from unexamined assumptions. Agents accept constraints that aren't real. They optimize things that don't matter. They polish drafts when the medium is wrong.

This protocol removes those escape hatches. It makes courage a rule, not a personality trait.

## Install

```bash
npx skills add zaghloulme/millionfold
```

Or manually — drop this folder into your skills directory:

```
~/.agents/skills/millionfold/SKILL.md
```

Any agent that supports the [Agent Skills](https://agentskills.io) format will discover it automatically.

[![skills.sh](https://skills.sh/b/zaghloulme/millionfold)](https://skills.sh/zaghloulme/millionfold)

## When it activates

The skill fires on strategy, planning, roadmapping, architecture decisions, or anytime an agent starts proposing solutions. It's designed to always apply — it's a thinking protocol, not a tool you reach for occasionally.

## What it costs

The protocol adds friction. That's intentional. A 30-minute assumption extraction saves weeks of rebuilding. The audit at the end catches errors that would ship to production.

## License

Proprietary. Free to use, share, and modify. Attribution appreciated.
