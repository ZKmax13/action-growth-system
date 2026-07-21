# Action Growth System

An open-source, guided personal growth skill for turning vague goals into clear actions, daily evidence, and iterative improvement.

## What it solves

People often know what they want—lose weight, create consistently, study, or change careers—but cannot identify the real point where action breaks down. This skill helps users:

1. Diagnose the most likely action bottleneck from a real recent event.
2. Turn that diagnosis into a practical weekly plan with a standard action, fallback action, and recovery rule.
3. Record daily actions in a five-field review.
4. Use evidence from those reviews to adjust the plan instead of blaming the user.

## Two modes

### 1. Consultation

Uses guided dialogue to clarify the goal, reconstruct the action breakdown, and produce a testable seven-day plan. It draws from 100 books across behavioral science, psychology, learning, systems thinking, economics, philosophy, neuroscience, evolution, and Eastern classics.

### 2. Daily Review

Users record five fields: today's goal, what they actually did, what was and was not completed, discoveries or causes, and tomorrow's initial plan. The skill responds with evidence, effective actions, bottleneck analysis, one adjustment for tomorrow, and one variable to track.

## Structure

```text
action-system-loop/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── action-diagnostic-model.md
    ├── action-templates.md
    ├── book-graph-routing.md
    ├── booklist-zh.md
    ├── eastern-wisdom.md
    ├── foundations-50-books.md
    ├── product-system-design.md
    ├── source-priority.md
    └── theory-routing.md
```

## Use

Copy this folder into your local skills directory, then invoke it when you need help with habits, procrastination, consistent creative output, study, or personal growth reviews.

The skill does not diagnose mental illness, replace clinical care, or promise outcomes such as weight loss, income, or promotion. It treats theories as hypotheses and gives priority to a user's repeated action records and real-world constraints.

## License

MIT
