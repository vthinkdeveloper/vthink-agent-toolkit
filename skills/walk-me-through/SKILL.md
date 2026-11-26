---
name: walk-me-through
description: Lightweight alignment for one simple topic, such as a single PR review comment, a bug, a design choice or one mechanism in the code. Explains it as a numbered sequence of short steps, ONE STEP PER TURN, from the basics up to the decision, waiting for the user between steps and answering any question they raise before moving on. No document, no badges, no prerequisite map, no multiple-choice menus. Use when the user says "walk me through", "step by step", "one step at a time", "explain this comment", "align me on this" for something small, or invokes /walk-me-through. For a whole plan or many claims, use work-towards-alignment instead.
---

# walk-me-through

Explain one topic to the user in small steps, one step per turn, so that by the last step they understand it well enough to make the decision it leads to.

This is the lightweight sibling of `work-towards-alignment`. It exists because, for a single comment or concept, a full alignment document is more ceremony than the topic needs, while a single long answer is too much to absorb at once. The user confirmed this shape works: a PR review comment was walked through in ten steps, one per turn, and they asked for it to become a skill. It must stay simple; when in doubt, leave a feature out.

## When to use it, and when not

- **Use it** for one topic that fits in roughly 5 to 12 steps: a review comment, a bug and its fix, why a design was chosen, how one piece of code behaves.
- **Do not use it** for a whole plan or a set of independent claims. Stop and say so in one line, suggesting `work-towards-alignment` or separate walks, if planning shows the topic needs more than about 12 steps, or if the conclusion turns out to hinge on several independent questions.

## Before step 1

1. **Gather the facts first, following the behaviour rather than the file.** Read the code under discussion and also its callers, the schema, the configuration, the tests and any measurements that bear on it. Every step must use the real names from the codebase (class, method, table, file and line), so check them before starting. In the session this skill came from, a race condition that looked real from one file turned out to be impossible once the method that creates the records was read.
2. **Plan the sequence, without showing it.** This order is a default checklist, not a script; reorder when the topic needs it (for example, a bug walk may open with the symptom) and skip steps that do not apply:
   1. What the thing is, and where it lives (context before mechanics).
   2. How it works today.
   3. The problem or risk.
   4. What the code already does about it, if anything.
   5. The claim under discussion, for example what a reviewer says, clearly labelled as their claim.
   6. The proposed fix.
   7. What we found: measurements, code reading, external review, clearly labelled as our finding.
   8. What that means.
   9. The decision.

   The plan is provisional. Re-check the evidence and revise it whenever a question or correction from the user changes a premise.
3. **Open with one line** saying what the walk covers and roughly how many steps, then send step 1 in the same message. Do not list all the step titles.

## Each step

- Title it `**Step N. <a concrete named topic>.**`, never a vague heading. Each step names at least one real artifact: a method, class, table, SQL statement, test, config key or review comment.
- Usually two to six plain sentences; fewer when a single precise observation is enough. At most one short code block, only when the code itself is the point.
- One idea per step. If a step needs "and also", split it.
- Name every noun. No sentence opens with a pronoun whose antecedent is not in that same sentence. Never refer to tool output the user has not seen.
- When it matters to the conclusion, say how certain a statement is: **checked** (seen in the code or measured), **inferred** (reasoned from what was checked), or **not verified**. A reviewer's claim is not verified until someone has checked it.
- End the message after the step. Do not add a menu, a recap, or "want me to continue?".

## Between steps

- **"Next", or "ns" (short for "next step"), means move on, and nothing more.** It is never evidence that the user agrees or understands.
- **The user asks a question:** answer that question directly and briefly, in complete sentences, then stop. Do not advance or preview the next step. If the answer shows the current step was wrong, say so plainly and repair that step, still without moving on.
- **The user pushes back or spots a flaw:** check it against the code or the evidence, say plainly whether they are right, and adjust the remaining steps. In the session this skill came from, the user noticed that the behaviour described as H2's "SERIALIZABLE" did not sound serializable, and later that a claimed race could not happen; both observations were correct and changed the conclusion.
- **The user asks about status** ("did you make the fix?", "where is this?"): answer exactly, in one or two sentences, distinguishing what exists in the code today from what is only proposed or tested elsewhere.

## Before the last step: one optional check

When the conclusion rests on a cause-and-effect claim (a race, a lifecycle, a failure mode, a design trade-off), ask one short, neutral prediction question before the decision, and wait for the answer. For example: "If two saves both read revision 5 before either writes, what happens?" Correct any gap in the answer in a sentence or two. Skip the check for a plain code tour, or if the user says to skip it.

## The last step

State the decision in one sentence, give a recommendation with its reason, and say what would change that recommendation. Then ask for the user's choice: one question, not a menu. A walk with no decision ends with its conclusion instead.

If the walk surfaced something the user should remember, such as a correction to a reviewer or a decision taken, offer to record it in the relevant PR reply, ticket or memory, but only after the decision.

## Hard rules

- One step per turn. Sending several steps in one message breaks the skill.
- No files, no badges, no `AskUserQuestion` menus.
- Keep a reviewer's claim and our finding in separate, labelled steps, so the user always knows whose statement they are reading.
- Never mark something as done or decided on the user's behalf.
- No em dashes anywhere.
