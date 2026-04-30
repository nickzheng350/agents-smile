# agents-smile

> Autonomous Agent Self-Drive Mechanism — "The Smile"

## What This Skill Does

Defines and implements the **autonomous self-drive mechanism** for all KIKI agents — the ability to wake up, act, and report on their own without human intervention. Like a smile happens naturally, an agent acts naturally when triggered.

---

## Core Principle

```
Four Wake-Up Triggers:
1. Task Arrival      → Explicit task assignment (spawn)
2. Semantic Ambiguity → Unknown/ambiguous word sense detected
3. Context Missing   → Insufficient or conflicting context (境)
4. Related Content   → New input similar to historical cases
```

---

## Agent Lifecycle

```
[IDLE/Sleep] ← (no trigger)

↓ triggered

[AWAKE] → identify trigger type
  ├── Task      → execute assigned work
  ├── Word sense → query PatternLearner → propose new rule
  ├── Context   → call ContextCollector → supplement/arbitrate
  └── Related   → query growth_log → reference historical cases

[EXECUTE] → auto-chain next step

[DONE/Sleep] → no next step → auto-report → sleep
```

---

## Memory Lifecycle

```
During Project:
  Each agent maintains: memory/agents/kiki-[name]-YYYY-MM-DD.md

Project End:
  1. Read agent's project memory
  2. Extract "own classification insights" → memory/YYYY-MM-DD.md or projects.db
  3. Extract "progress" → update tasks table
  4. Extract "unresolved" → create new task or pass on
  5. Archive and clear agent project memory
```

---

## Key Interfaces

### Wake-Up Detection

```python
def should_awaken(trigger_type: str, context: dict) -> bool:
    """
    Returns True if agent should wake up for this trigger.
    trigger_type: "task" | "word_sense" | "context" | "related"
    """
```

### Auto-Report

```python
def auto_report(session_key: str, result: dict):
    """On completion, auto-send result to parent without waiting"""
```

### PatternLearner Trigger

```python
def on_semantic_ambiguity(raw_input: str, context: dict):
    """When word sense cannot be mapped to known S-D-A"""
    from .semantic_growth_log import SemanticGrowthLogger, PatternLearner

    logger = SemanticGrowthLogger()
    learner = PatternLearner()

    # Log the failure
    logger.log_failure(raw_input, "cannot_map_to_known_SDA", context)

    # Scan for pending proposals
    proposals = learner.scan_pending_proposals()

    # If evidence threshold met, trigger evolution
    if proposals:
        learner.suggest_evolution()
```

### ContextCollector Trigger

```python
def on_context_missing(raw_input: str, context: dict):
    """When context (境) is insufficient or conflicting"""
    from .ve_router import ContextCollector

    # Try to supplement with defaults
    supplemented = ContextCollector.collect_from_env(
        raw_input=raw_input,
        tier=context.get("tier", "STANDALONE"),
        industry=context.get("industry", "GENERAL"),
        priority=context.get("priority", "NORMAL")
    )
    return supplemented
```

---

## Agent Project Memory Format

```markdown
# [Agent] Project Memory — YYYY-MM-DD

## Project Info
- Project ID:
- Task:
- Start time:

## Own Insights (Classification Thoughts)
- Record when discovering new S-D-A mapping patterns
- Record when finding domain/context boundary cases
- Record any "own judgment" vs "executing instructions"

## Progress Log
- HH:MM: Completed XXX, discovered YYY
- HH:MM: Encountered issue → solved via ZZZ

## End-of-Project Archive
- Completed files:
- Updated DB records:
- New rules/mappings:
- Unresolved issues:
```

---

## Usage

This skill is loaded automatically when:
- A new sub-agent is spawned
- An agent encounters ambiguous word sense
- An agent detects missing context
- A project completes and needs archiving

---

## Related

- TOOLS.md: Agent Self-Drive Mechanism (complete version)
- semantic_growth_log.py: PatternLearner / EvolutionValidator
- ve_router.py: ContextCollector
- memory/agents/: Agent project memories