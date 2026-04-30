# agents-smile

> **Autonomous Agent Self-Drive Mechanism**
> *"Like a smile happens naturally, an agent acts naturally when triggered."*

---

## What Is This?

**agents-smile** is KIKI's autonomous agent self-drive mechanism skill.

It defines how every KIKI agent wakes up, acts, and reports — **without human intervention**. Just as a smile is natural and effortless, an agent equipped with this skill knows exactly when to act, how to think, and when to rest.

---

## Core Concept

### The Four Wake-Up Triggers

An agent equipped with `agents-smile` awakens when any of these four conditions occur:

| Trigger | Description | Agent Response |
|---------|-------------|----------------|
| **Task Arrival** | A new task is explicitly assigned | Wake up → Execute immediately |
| **Word Sense Ambiguity** | Input cannot be mapped to known S-D-A | Wake up → Query SemanticGrowthLog → Propose new rule |
| **Context Missing/Conflict** | Insufficient or conflicting 境 (context) | Wake up → Call ContextCollector → Supplement or arbitrate |
| **Related Content待处理** | New input is similar to historical cases | Wake up → Suggest referencing past handling |

---

## The Self-Drive Cycle

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   [IDLE/Sleep] ──(no trigger)──→ [Sleeping]            │
│                         ↑                               │
│                         │                               │
│         ┌───────────────┴───────────────┐               │
│         │                               │               │
│         │     ↓ triggered ↓             │               │
│         │                               │               │
│         ▼                               ▼               │
│   [AWAKE] ──────────────────────→ [IDENTIFY]          │
│         │                               │               │
│         │    identify trigger type:    │               │
│         │                               │               │
│         ├── Task ──────────→ execute   │               │
│         ├── Word Sense ──→ PatternLearner│              │
│         ├── Context ─────→ ContextCollector│            │
│         └── Related ─────→ growth_log query│            │
│                                                   │     │
│                                                   ↓     │
│                                    [EXECUTE] → [AUTO-CHAIN] │
│                                                   │     │
│                                                   ↓     │
│                                          [DONE/SLEEP]     │
│                                          auto-report →    │
│                                          no next step →  │
└─────────────────────────────────────────────────────────┘
```

---

## Agent Memory Lifecycle

### During Project

Each agent maintains its own project memory file:

```
E:\openclaw\workspace\memory\agents\
  kiki-dev-2026-04-30.md
  kiki-check-2026-04-30.md
  kiki-chain-2026-04-30.md
```

**Memory Content:**
- Project info (ID, task, start time)
- **Own classification insights** (own judgments vs executing instructions)
- Progress log (timestamps)
- End-of-project archive checklist

### On Project Completion

1. Read agent's project memory
2. Extract "own classification insights" → `memory/YYYY-MM-DD.md` or `projects.db`
3. Extract "progress" → update tasks table
4. Extract "unresolved issues" → create new task or pass on
5. Archive and clear agent's project memory file

---

## Key Interfaces

### Wake-Up Detection

```python
def should_awaken(trigger_type: str, context: dict) -> bool:
    """
    trigger_type: "task" | "word_sense" | "context" | "related"
    Returns True if agent should wake up for this trigger.
    """
```

### Auto-Report

```python
def auto_report(session_key: str, result: dict):
    """On completion, auto-send result to parent without waiting"""
```

### PatternLearner Trigger (Word Sense Ambiguity)

```python
def on_semantic_ambiguity(raw_input: str, context: dict):
    from .semantic_growth_log import SemanticGrowthLogger, PatternLearner
    logger = SemanticGrowthLogger()
    learner = PatternLearner()
    logger.log_failure(raw_input, "cannot_map_to_known_SDA", context)
    proposals = learner.scan_pending_proposals()
    if proposals:
        learner.suggest_evolution()
```

### ContextCollector Trigger (Context Missing/Conflict)

```python
def on_context_missing(raw_input: str, context: dict):
    from .ve_router import ContextCollector
    supplemented = ContextCollector.collect_from_env(
        raw_input=raw_input,
        tier=context.get("tier", "STANDALONE"),
        industry=context.get("industry", "GENERAL"),
        priority=context.get("priority", "NORMAL")
    )
    return supplemented
```

---

## The "Smile" Philosophy

> **The Four Core Mechanisms:**

1. **Task Arrival → Automatic Wake-Up**
   - Spawn description = wake-up condition
   - No external trigger needed

2. **Step Auto-Chaining**
   - Previous agent completes → Next agent automatically awakens
   - No polling required

3. **Completion → Auto-Report**
   - Completion event drives reporting
   - No waiting, no accumulation

4. **No Task → Automatic Sleep**
   - All tasks done → Enter idle/sleep
   - New task arrives → Automatically wake up

---

## Project Memory Template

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

This skill loads automatically when:
- A new sub-agent is spawned
- An agent encounters ambiguous word sense
- An agent detects missing/conflicting context
- A project completes and needs archiving

---

## Related Skills

| Skill | Purpose |
|-------|---------|
| `semantic_growth_log` | PatternLearner / EvolutionValidator for self-evolution |
| `ve_router` | ContextCollector for 境 (context) management |
| `agents-smile` | This skill — autonomous self-drive mechanism |

---

## Summary

**agents-smile** makes agents **self-driven** — like a smile is natural, not forced.

Every agent:
- Knows when to wake up (4 triggers)
- Knows what to do (auto-chain steps)
- Knows when to rest (idle on no tasks)
- Grows smarter over time (semantic growth log)

The mechanism is complete, autonomous, and requires **zero human intervention** to run.