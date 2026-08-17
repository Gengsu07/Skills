# CURRICULUM.md Format

`CURRICULUM.md` lives at the workspace root, next to `MISSION.md`. It is the **Advisor** artifact: the plan that turns the mission into lessons. Every teaching decision — what to teach next, what to skip, what counts as done — traces back here.

## Template

```md
# Curriculum: {Topic}

## Destination
{What the user will know or be able to do at the end. One paragraph; points back to [[MISSION.md]].}

## Baseline
{Where the user is now: prior knowledge, skills, and gaps — from the mission interview and the learning records.}

## Sequence
1. {Stage 1 — the first thing to learn, tied to a lesson or group of lessons}
2. {Stage 2}
3. {…}

## Cut list
- {Topic deliberately deferred — and why. Protects focus and working memory.}

## Milestones
- [ ] **M1: {Name}** — deliverable: {concrete output the user produces}. Proves: {what mastery it demonstrates}.
- [ ] **M2: {Name}** — deliverable: {…}. Proves: {…}
```

## Rules

- **One milestone, one deliverable.** A milestone without a user-produced output is a checkmark, not proof. Deliverables live in `./deliverables/`; the agent reviews them as Editor (see [SKILL.md](./SKILL.md#the-editor)).
- **The cut list is a feature.** It is easier to learn when you know what you are allowed to ignore. If a topic is not on the sequence, it is cut until the plan says otherwise.
- **Keep the sequence small.** Plan one stage ahead in detail; sketch the rest. The plan changes as the user learns.
- **Revise with evidence.** When a milestone is met, a gap is found, or the mission shifts, update this file — and write a learning record explaining the change.
- **Sync with the mission.** If `MISSION.md` and `CURRICULUM.md` disagree, stop and fix the curriculum. The mission wins.
