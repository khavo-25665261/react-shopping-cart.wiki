# End-to-End Spec-Driven Development (SDD) Guide
## Beginner-Friendly, Practical, and Prompt-Driven

This guide explains how to apply **Spec-Driven Development (SDD)** step by step in real software development, using a practical workflow from idea to release. It also includes **standard prompts** you can use with **GitHub Copilot** or **Claude Code** at each step.

---

# 1. What SDD Means

- **Spec-Driven Development** means you define the feature clearly before implementation.
- The development flow is:
  - **Problem**
  - **Spec**
  - **Design**
  - **Tasks**
  - **Implementation**
  - **Validation**
  - **Release**
- The main principle:
  - **Do not start coding until the feature is clear enough to describe, review, implement, and test.**

---

# 2. Core SDD Folder Structure

- Use this structure inside your repository:

```text
/specs/
  feature-name/
    spec.md
    design.md
    tasks.md
    execution-plan.md
.github/
  copilot-instructions.md
```

- Recommended meaning:
  - `spec.md`
    - Defines **what** and **why**
  - `design.md`
    - Defines **how**
  - `tasks.md`
    - Defines **execution steps**
  - `execution-plan.md`
    - Defines **delivery order, owners, dependencies, and PR strategy**

---

# 3. End-to-End SDD Workflow

## Step 1 — Understand the Problem

- **Goal**
  - Understand the user problem or business need before talking about code.

- **Actions**
  - Identify who the user is.
  - Identify what problem they have.
  - Identify why the problem matters.
  - Identify what outcome should improve.
  - Keep the scope small enough for one feature or one thin slice.

- **Output**
  - Clear problem statement
  - Feature goal
  - Initial scope

- **Best practices**
  - Start from user value, not from implementation.
  - Keep the first version small.
  - Define what success looks like.

- **Standard prompt**
```text
Help me clarify this feature idea before implementation.

Feature idea:
[PASTE IDEA]

Please rewrite it into:
1. user problem
2. business goal
3. target user
4. expected outcome
5. thin-slice scope for first delivery
```

## Step 2 — Analyze the Existing Repository

- **Goal**
  - Understand where the feature should fit in the existing codebase.

- **Actions**
  - Review repository structure.
  - Identify architecture style.
  - Find similar features or patterns.
  - Identify key files:
    - routes/controllers
    - services
    - models/types
    - UI components
    - tests
  - Identify coding, testing, and naming conventions.

- **Output**
  - Repo understanding summary
  - Candidate files and modules
  - Constraints and reuse opportunities

- **Best practices**
  - Reuse existing repo patterns.
  - Do not invent a new architecture unless necessary.
  - Look for similar implemented flows first.

- **Standard prompt**
```text
Analyze this repository and explain:

1. architecture style
2. key layers and responsibilities
3. naming conventions
4. testing patterns
5. files or modules most relevant to implementing this feature:
   [PASTE FEATURE IDEA]

Please recommend where the feature should fit and what existing patterns should be reused.
```

## Step 3 — Draft `spec.md`

- **Goal**
  - Write a clear product/feature spec that defines behavior and scope.

- **Actions**
  - Create `/specs/<feature-name>/spec.md`
  - Include:
    - Background
    - Problem
    - Goal
    - Non-goals
    - Users
    - User story
    - Functional requirements
    - Acceptance criteria
    - Edge cases
    - Success metrics

- **Output**
  - First version of `spec.md`

- **Best practices**
  - Keep spec focused on **what** and **why**.
  - Avoid detailed technical implementation here.
  - Make acceptance criteria testable.
  - Include explicit non-goals.

- **Recommended `spec.md` structure**
```md
# Feature

## Background

## Problem

## Goal

## Non-Goals

## Users

## User Story

## Functional Requirements

## Acceptance Criteria

## Edge Cases

## Success Metrics
```

- **Standard prompt**
```text
Generate a clean spec.md for this feature.

Feature:
[PASTE FEATURE IDEA]

Please include:
- Background
- Problem
- Goal
- Non-Goals
- Users
- User Story
- Functional Requirements
- Acceptance Criteria
- Edge Cases
- Success Metrics

Keep the scope small enough for an initial thin-slice release.
```

## Step 4 — Review and Refine `spec.md`

- **Goal**
  - Remove ambiguity before design and implementation.

- **Actions**
  - Review the spec with team members.
  - Check:
    - unclear requirements
    - missing edge cases
    - vague acceptance criteria
    - hidden scope creep
    - contradictions

- **Output**
  - Approved `spec.md`

- **Best practices**
  - If QA cannot test it, the acceptance criteria are probably too vague.
  - If the feature can silently expand, the non-goals are too weak.
  - If the AI could guess behavior, the spec is too ambiguous.

- **Standard prompt**
```text
Review this spec.md and identify:

1. ambiguous requirements
2. missing edge cases
3. vague acceptance criteria
4. hidden scope creep
5. assumptions that should be made explicit

Then propose an improved version.
```

## Step 5 — Draft `design.md`

- **Goal**
  - Define how the feature fits into the codebase.

- **Actions**
  - Create `/specs/<feature-name>/design.md`
  - Include:
    - Relevant existing system
    - Proposed changes
    - Data flow
    - API/interface changes
    - Files to change
    - Testing plan
    - Risks
    - Open questions

- **Output**
  - First version of `design.md`

- **Best practices**
  - `spec.md` = what and why
  - `design.md` = how
  - Reference actual existing repo files where possible.
  - Keep the design realistic for the existing codebase.

- **Recommended `design.md` structure**
```md
# Technical Design

## Relevant Existing System

## Proposed Changes

## Data Flow

## API / Interface Changes

## Files to Change

## Testing Plan

## Risks

## Open Questions
```

- **Standard prompt**
```text
Based on this spec.md and the repository structure, generate a design.md with:

- Relevant Existing System
- Proposed Changes
- Data Flow
- API / Interface Changes
- Files to Change
- Testing Plan
- Risks
- Open Questions

Use existing repository patterns and keep the implementation thin-slice friendly.
```

## Step 6 — Review and Refine `design.md`

- **Goal**
  - Confirm the technical plan is feasible and aligned.

- **Actions**
  - Review with engineers and platform/security if needed.
  - Confirm:
    - architecture fit
    - reuse opportunities
    - missing dependencies
    - testing approach
    - rollout constraints
    - performance/security concerns

- **Output**
  - Approved `design.md`

- **Best practices**
  - Validate against repo reality, not just theory.
  - Remove overly large refactors from the first slice.
  - Record important open questions instead of hiding them.

- **Standard prompt**
```text
Review this design.md and identify:

1. technical risks
2. missing dependencies
3. architecture mismatches
4. missing test coverage areas
5. simplifications for a first thin slice

Then propose a refined version.
```

## Step 7 — Create `tasks.md`

- **Goal**
  - Break the feature into small, reviewable execution tasks.

- **Actions**
  - Create `/specs/<feature-name>/tasks.md`
  - Split tasks into small slices such as:
    - setup
    - contract
    - business logic
    - UI
    - testing
    - analytics
    - cleanup

- **Output**
  - `tasks.md` with small implementable tasks

- **Best practices**
  - One task should be small enough for one focused PR when possible.
  - Avoid vague tasks like “build feature”.
  - Group by delivery slice or layer.

- **Recommended `tasks.md` structure**
```md
# Tasks

## Setup
- [ ] task

## Backend / Service
- [ ] task

## Frontend / UI
- [ ] task

## Quality / Testing
- [ ] task

## Analytics / Release
- [ ] task
```

- **Standard prompt**
```text
Break this approved design into small implementation tasks.

Requirements:
- tasks should be small enough for focused PRs
- tasks should be ordered logically
- tasks should align to the spec acceptance criteria
- include testing tasks

Please output a clean tasks.md.
```

## Step 8 — Create `execution-plan.md`

- **Goal**
  - Define delivery order, owners, dependencies, and merge strategy.

- **Actions**
  - Create `/specs/<feature-name>/execution-plan.md`
  - Include:
    - feature objective
    - delivery order
    - dependencies
    - owner per task or slice
    - PR strategy
    - review checkpoints

- **Output**
  - `execution-plan.md`

- **Best practices**
  - Useful when multiple engineers share a repo.
  - Define shared-file coordination early.
  - Prefer sequential or clearly separated slices over overlapping work.

- **Recommended `execution-plan.md` structure**
```md
# Execution Plan

## Objective

## Delivery Order

## Dependencies

## Owners

## PR Strategy

## Validation Checkpoints

## Risks / Coordination Notes
```

- **Standard prompt**
```text
Create an execution-plan.md for this feature.

Include:
- objective
- delivery order
- dependencies
- task ownership suggestions
- PR strategy
- validation checkpoints
- shared file coordination risks

Assume a beginner team using SDD.
```

## Step 9 — Final Planning Review Before Coding

- **Goal**
  - Confirm the feature is ready for implementation.

- **Actions**
  - Review:
    - `spec.md`
    - `design.md`
    - `tasks.md`
    - `execution-plan.md`
  - Confirm:
    - scope is clear
    - design is feasible
    - tasks are small
    - test plan exists
    - owners are clear

- **Output**
  - Approved implementation start

- **Best practices**
  - Do not start coding if the spec is still unclear.
  - Do not start coding if tasks are still too large.
  - Freeze the first thin slice before implementation begins.

- **Standard prompt**
```text
Review the following SDD package for implementation readiness:

- spec.md
- design.md
- tasks.md
- execution-plan.md

Please identify:
1. anything unclear
2. anything too large
3. missing dependencies
4. missing validation steps
5. recommendations before coding starts
```

## Step 10 — Implement One Task Slice at a Time

- **Goal**
  - Implement safely and incrementally.

- **Actions**
  - Pick one task from `tasks.md`
  - Implement only that slice
  - Keep changes small
  - Add or update tests for that slice
  - Avoid changing unrelated files

- **Output**
  - Working code for one slice
  - Tests for the slice

- **Best practices**
  - Build incrementally:
    - contract
    - logic
    - UI
    - edge cases
    - analytics
  - Do not ask AI to implement the whole feature at once.
  - Keep each implementation step reviewable.

- **Standard prompt**
```text
Read:
- /specs/<feature-name>/spec.md
- /specs/<feature-name>/design.md
- /specs/<feature-name>/tasks.md

Implement only this task:
[PASTE TASK]

Requirements:
- follow repository conventions
- keep changes minimal
- do not modify unrelated files
- add or update tests for this task
- summarize files changed and why
```

## Step 11 — Validate Each Slice Against the Spec

- **Goal**
  - Ensure implementation matches the intended behavior.

- **Actions**
  - Compare the implemented slice against acceptance criteria.
  - Check for:
    - spec drift
    - missing edge cases
    - hidden extra scope
    - untested behavior

- **Output**
  - Validation summary per slice

- **Best practices**
  - Validate against the spec, not memory.
  - Catch drift early instead of at the end.
  - Document what acceptance criteria are already covered.

- **Standard prompt**
```text
Compare this implementation to spec.md.

Please identify:
1. which acceptance criteria are satisfied
2. what is still missing
3. any behavior that drifted from the spec
4. any missing tests
5. any unintended scope expansion
```

## Step 12 — Open a Small Pull Request

- **Goal**
  - Keep reviews focused and traceable.

- **Actions**
  - Create one PR for one task slice or tightly related slice.
  - In the PR description include:
    - linked spec
    - linked design
    - completed tasks
    - acceptance criteria covered
    - risks / open questions

- **Output**
  - Small focused PR

- **Best practices**
  - One PR should tell one clear story.
  - Avoid combining multiple unrelated features.
  - Keep PRs easy for humans and AI review.

- **Standard PR summary template**
```md
## Summary
Implemented:
- [task name]

## Related SDD Docs
- spec.md:
- design.md:
- tasks.md:

## Acceptance Criteria Covered
- [criterion]
- [criterion]

## Tests
- [test added or updated]

## Risks / Notes
- [note]
```

- **Standard prompt**
```text
Draft a PR summary for this implementation.

Include:
- implemented task
- files changed
- related acceptance criteria
- tests added
- risks or open questions

Keep it concise and review-friendly.
```

## Step 13 — Review PR Against Spec and Design

- **Goal**
  - Ensure the code is correct, aligned, and maintainable.

- **Actions**
  - Review code for:
    - spec alignment
    - design alignment
    - repo conventions
    - test quality
    - edge case coverage
    - hidden refactor or scope creep

- **Output**
  - Review comments and approval decision

- **Best practices**
  - Human review remains required.
  - AI review is useful, but it is not the final authority.
  - Reviewers should explicitly check acceptance criteria.

- **Standard prompt**
```text
Review this PR against:
- spec.md
- design.md
- tasks.md

Please identify:
1. misalignment with the spec
2. design violations
3. missing tests
4. risky code paths
5. unnecessary complexity
6. possible simplifications
```

## Step 14 — Update Docs if New Discoveries Appear

- **Goal**
  - Keep the SDD package aligned with reality.

- **Actions**
  - If new tasks appear:
    - update `tasks.md`
  - If implementation approach changes:
    - update `design.md`
  - If user-facing behavior changes:
    - update `spec.md` first, then `design.md`, then `tasks.md`

- **Output**
  - Updated SDD documents in repo

- **Best practices**
  - Do not hide important changes in code only.
  - Keep the source of truth current.
  - New tasks are normal.

- **Decision rule**
  - **Behavior change** → update `spec.md`
  - **Technical change** → update `design.md`
  - **Execution change** → update `tasks.md`

- **Standard prompt**
```text
We discovered additional work during implementation.

Please classify the following items as:
1. spec change
2. design change
3. task-only change

Items:
[PASTE ITEMS]

Then propose the exact updates needed to the SDD documents.
```

## Step 15 — Final Feature Validation

- **Goal**
  - Confirm the feature is complete and correct end to end.

- **Actions**
  - Validate all acceptance criteria
  - Validate edge cases
  - Run tests
  - Check observability / analytics if relevant
  - Confirm no critical known issues remain

- **Output**
  - Ready-for-release validation result

- **Best practices**
  - Validate feature behavior from `spec.md`.
  - Ensure tests match actual requirements.
  - Confirm the thin slice is complete before expanding scope.

- **Standard prompt**
```text
Create a final validation checklist based on this spec.md and design.md.

Include:
- acceptance criteria validation
- edge case validation
- tests to run
- release readiness checks
- known risks to confirm before release
```

## Step 16 — Release and Demo

- **Goal**
  - Deliver the feature and communicate clearly.

- **Actions**
  - Release using team process
  - Demo the feature using the spec
  - Show:
    - problem
    - implemented solution
    - acceptance criteria met
    - lessons learned

- **Output**
  - Demo summary
  - Release notes
  - Lessons learned

- **Best practices**
  - Demo from the spec, not from memory.
  - Show what was intentionally out of scope.
  - Capture learnings for the next feature.

- **Standard prompt**
```text
Draft a short demo summary for this feature.

Include:
1. problem solved
2. thin-slice scope delivered
3. acceptance criteria met
4. anything intentionally left out
5. lessons learned for the next iteration
```

---

# 4. Standard SDD Best Practices

- Always write the spec before coding.
- Keep one feature = one spec package.
- Separate:
  - spec = what and why
  - design = how
  - tasks = execution
- Keep tasks small and PRs focused.
- Reuse repo patterns.
- Include explicit non-goals.
- Make acceptance criteria testable.
- Validate against the spec continuously.
- Update SDD docs when reality changes.
- Use AI to assist, not to invent requirements.
- Prefer thin slices over broad feature jumps.
- Keep human review in every stage.

---

# 5. Common Mistakes to Avoid

- Starting implementation with only a vague ticket
- Mixing product requirements and technical design in one document
- Asking AI to implement the whole feature at once
- Skipping non-goals
- Writing tasks that are too large
- Not updating docs after new discoveries
- Allowing multiple people to implement the same feature independently without shared spec/design
- Reviewing code without referencing the spec

---

# 6. Recommended Team Workflow for Beginners

- If your team is new to AIT and SDD:
  - Start with **one thin-slice feature**
  - Use **one shared SDD package**
  - Review spec and design together
  - Split implementation by non-overlapping tasks
  - Use AI in bounded steps
  - Keep each PR small
  - Demo at the end of the sprint
  - Capture lessons into templates and prompt packs

---

# 7. Simple End-to-End SDD Checklist

## Before coding
- [ ] Problem is clear
- [ ] `spec.md` is drafted
- [ ] `spec.md` is reviewed
- [ ] `design.md` is drafted
- [ ] `design.md` is reviewed
- [ ] `tasks.md` is created
- [ ] `execution-plan.md` is created if needed
- [ ] First thin slice is approved

## During coding
- [ ] One task at a time
- [ ] Tests added or updated
- [ ] Validation against acceptance criteria
- [ ] Small PR opened
- [ ] PR reviewed against spec/design

## Before release
- [ ] All acceptance criteria validated
- [ ] Edge cases checked
- [ ] Tests passing
- [ ] Documentation updated
- [ ] Demo summary prepared

---

# 8. Final Rule

- **If the feature is not clear, keep working on the spec.**
- **If the implementation approach is unclear, keep working on the design.**
- **If the work is too large, keep refining the tasks.**
- **Only then should coding begin.**
