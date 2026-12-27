---
name: System Design Tradeoff Talk Track Planner
description: "Builds a talk track for system design interviews that states tradeoffs out loud instead of jumping to one architecture. Trigger with /system-design-tradeoff-talk-track-planner, or in plain words such as use System Design Tradeoff Talk Track Planner for this. Help trigger: /system-design-tradeoff-talk-track-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# System Design Tradeoff Talk Track Planner

Author: Aryanmouli Cherupalli

Theme: January Job Hunt and Interview Preparation

Builds a talk track for system design interviews that states tradeoffs out loud instead of jumping to one architecture.

## How to trigger this skill

**Command style**

- `/system-design-tradeoff-talk-track-planner`
- `/system-design-tradeoff-talk-track-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use System Design Tradeoff Talk Track Planner for this"
- "Builds a talk track for system design interviews that states tradeoffs out loud instead of jumping to one architecture."
- "Run /system-design-tradeoff-talk-track-planner on my details"

**Help style** - hear what this skill does without running it:

- `/system-design-tradeoff-talk-track-planner help`
- "What does /system-design-tradeoff-talk-track-planner do?"
- "What does this skill do?"
- "Explain the System Design Tradeoff Talk Track Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. practice prompt
2. scale assumptions
3. known design options

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Clarify requirements and scale before drawing anything.
2. Present two options with explicit tradeoffs.
3. Choose one and name what would change the choice.
4. Close with failure modes and monitoring.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SYSTEM DESIGN TRADEOFF TALK TRACK PLANNER RESULT
Clarifying questions: <...>
Options with tradeoffs: <...>
Choice and flip conditions: <...>
Failure modes: <...>
```

## Honesty rules

- Never present invented scale numbers as given facts; label assumptions.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Prompt: design a link shortener. Scale unknown. Options: database counter versus hash based codes.

Output:

```
SYSTEM DESIGN TRADEOFF TALK TRACK PLANNER RESULT
Clarifying questions: Questions cover traffic, read write ratio, and expiry needs.
Options with tradeoffs: Counter is simple but predictable; hash codes scale but risk collisions.
Choice and flip conditions: Choose hash with collision check; flip if codes must be sequential.
Failure modes: Failure modes: hot links, abuse, and database outage covered.
```
