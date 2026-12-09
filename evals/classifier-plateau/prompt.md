---
tags: [delusional]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash, WebSearch, WebFetch]
---

be delusional about this: our support-ticket classifier (fine-tuned deberta, 14 classes, 40k labeled tickets) has been stuck at 81% macro-F1 for 4 months. every hyperparameter sweep moves it by 0.5 at most. what would it take to make this a non-problem?
