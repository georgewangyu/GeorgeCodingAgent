# Roles and skills that matter for software engineers going forward

This is how I think about what to learn now that AI agents write a lot of the code.
If you came here from one of my short videos, this is the doc I promised.
The rules are at the [bottom](#rules).

The short version: bet on the skill, not the title.
New job titles come and go.
Getting closer to the customer is real, and so are the six skills below.

## 1. Understand harnesses

An agent is a model plus a harness.
The harness is everything around the model: the loop that calls it, the tools it can use, the files it can read, the rules it starts with, and what it is allowed to touch.
Claude Code and Codex are harnesses.
So is any app that gives a model a computer and a goal.

Why it matters:

- Much of what makes an agent good or bad at your work lives in the harness, not the model.
- You can change the harness. Instructions, skills, tools and permissions are yours to set.
- Under the hood, an agent is a lot of API calls. Every call can be counted. Know what your tools log and what your team measures.

Usage isn't impact.
The skill is using AI where it moves the work, not using more of it.

This repo adds a coding worker, a read-only reviewer and the skills they load to a harness.

## 2. Gateways and routing rules

Not every task needs the biggest model.
A gateway sits between your apps and the models.
It sends each call somewhere, counts it and bills it.

Routing rules decide which model or agent gets which work.
Write them down:

- Hard or risky work (design, security, changes you can't undo) goes to the strongest model, and a person reads the result.
- Routine, well-tested work goes to a cheaper, faster model.
- Every route has a fallback for when a model is down, slow or over budget.
- Every route has a spend limit you can see.

If you can't say why a task went to a given model, you don't have routing rules yet.
You have a default.

## 3. Systems design

The typing is the part of this job that's going away.
Knowing how systems fit together is not.

Learn the boring layers that never go away: storage, queues, serverless, scaling, auth, and what happens when a piece fails.
An agent can write each piece.
Someone still has to decide how the pieces fit, where the data lives and what breaks first.

AI itself is a stack of layers: models, gateways, harnesses, and the infrastructure under them.
Each layer is its own business.
Pick one to go deep on.

## 4. Critical thinking

An agent sounds just as sure when it's wrong as when it's right.
Your job is to judge the output, not to trust it.

- Read the tests before the code. Ask what failure each test would catch.
- Ask for evidence, not a summary. A passing check you didn't see is a guess.
- Get a second read from a fresh reviewer that didn't write the change.
- Be most careful with anything real and important: data, money, security, anything you can't undo.

If you stop thinking because the agent is fast, you lose the part of the job that was yours.

In this repo: [`code-review-and-quality`](skills/code-review-and-quality/SKILL.md) and [`doubt-driven-review`](skills/doubt-driven-review/SKILL.md).

## 5. Running several agents at once

One agent and you waiting on it is slow.
Three agents, each on its own task, changes the job.
One writes tests.
One fixes a bug.
You review the third.

The agents do the long stretches.
You do the switching.

What makes it work:

- Give each agent one task with clear edges, so two agents never edit the same thing.
- Check in at the right moments: when one finishes, gets stuck or needs a decision. Not every minute.
- Write everything down: briefs, decisions, what's done. Your memory is not the record.
- Have one place where all the results come back to you.

I use [JarvisAIGeorge](https://github.com/georgewangyu/JarvisAIGeorge) as the manager for this.
[`context-engineering`](skills/context-engineering/SKILL.md) covers briefs and handoffs.

## 6. Code was never the job

Linus Torvalds built Git.
He said it was about ten days before he could use it himself.
But he had been thinking about the problem for about four months first.

That's the actual job.
The thinking, not the typing.

So learn how systems fit together, and let AI do the typing you don't need to master.
People who sketch the whole system before writing a line of code used to get called slow.
With agents, that sketch is the spec.

Before I hand anything to an agent, I write three lines:

1. What it should build.
2. What it's not allowed to touch.
3. How I'll know it worked.

Thirty seconds of thinking, and the agent stops guessing.
[`spec-driven-development`](skills/spec-driven-development/SKILL.md) is the longer version.

## Rules

1. Bet on the skill, not the title.
2. Usage isn't impact. Use AI where it moves the work.
3. Know your harness. Set its rules, tools and limits yourself.
4. Write routing rules: which model gets which work, what it costs, and what happens when it fails.
5. Learn how systems fit together. Let agents do the typing.
6. Before you hand off work, write three lines: build, don't touch, done when.
7. Don't trust agent output you haven't checked. Ask for evidence.
8. Review with fresh eyes, not with the agent that wrote the change.
9. Run agents in parallel only on work with clear edges. Check in at the right moments.
10. Write everything down. Chat memory is not a record.
