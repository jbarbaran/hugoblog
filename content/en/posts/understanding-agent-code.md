+++
title = "The agent writes the code. Who understands it?"
date = 2026-12-23
draft = false
tags = ["ai", "agents", "code-review", "software-quality", "claude-code"]
categories = ["Technology"]
summary = "Tests, hooks, AI review and the awkward question: should we force engineers to review the code agents write? My proposal is to force the machines and trust the people."

[cover]
image = "/images/agent-code-cover.webp"
alt = "A robot produces a mountain of code while a confused engineer looks at it through a magnifying glass"
+++

Asking an AI agent for a feature and having a pull request (PR) ready in minutes is wonderful. The problem shows up six months later, when something breaks in production, you open the file and discover that nobody on the team knows why it was built that way. Not even the person whose name is on the commit.

Back in 2016 I wrote here about [Clean code](/en/posts/cleancode/) and about not skipping good practices because of deadlines. Ten years later the excuse has changed: now we move so fast that there is no time to read what we ship.

My proposal fits in one sentence: **force the machines and trust the people**. Tests and checks are not up for negotiation. Human review is agreed as a team, and focused where a mistake really hurts.

## The problem is understanding the code

Addy Osmani calls it [comprehension debt](https://addyosmani.com/blog/comprehension-debt/): the gap between the code that exists in your system and the code that some human actually understands. The code can be clean and the tests green while the debt keeps growing.

There is some data pointing that way. In an [Anthropic trial](https://www.anthropic.com/research/AI-assistance-coding-skills) with 52 engineers, most of them junior, those who used AI while learning a library scored 50% on a comprehension quiz, against 67% for those who coded by hand. That said, they used a chat assistant, not an agent.

You could argue that it doesn’t matter: if the code fails, let another agent fix it. And that is what will normally happen, because short of a cataclysm we are not going to stop using AI. But **the agent can write the fix; someone has to know whether it is the right one**. If nobody understands the code, all that is left is to accept whatever it proposes and cross your fingers.

Part of the problem is born before the first line: whatever you leave undefined in the task, the agent decides, and perhaps nobody sees it until it fails. A short specification, with limits and acceptance criteria, avoids many of those surprises and later helps you check the code.

## What you can automate

If a machine can check it, a person shouldn’t. Human attention is the scarce resource, so let’s not spend it on semicolons.

### Tests: your contract with the agent

Unit, integration or end-to-end, tests put in writing what the code must do. The trap is letting the agent write both the code and the tests. If it misunderstood the requirement, it misunderstood it twice, and everything comes out green. That is why a person validates the acceptance criteria, and why changes to existing tests deserve more attention than the code itself.

### Hooks: don’t rely on goodwill

You can write “always run the linter” in the agent’s instructions, and it almost always will. A [hook](https://code.claude.com/docs/en/hooks) is a command that the tool runs by itself at a specific moment, without the model getting to decide. For example, when the agent thinks it has finished, it runs lint and tests and, if anything fails, hands the error back to be fixed.

But anyone can disable it on their own machine, so it is not the final barrier. **The hook gives fast feedback; continuous integration has the last word.**

### Skills: a first review that never gets tired

The linter doesn’t know whether the PR does what was asked for. A reviewing agent can give a first opinion, and with a [skill](https://code.claude.com/docs/en/skills), a set of reusable instructions, the whole team uses the same criteria. I would ask it for three things: compare the PR with what the task asked for, point out changes nobody requested, and name the three parts a person must read. That last one is my favourite: instead of replacing you, it tells you where to look.

**A trick: don’t review in the same session where the code was written.** That conversation is full of the reasoning that led to the code, and the agent can easily take it for granted. Open a new session, so it judges the result and not the intentions. The [Claude Code documentation](https://code.claude.com/docs/en/best-practices) recommends it too. Even so, don’t trust it completely: two similar models may share the same blind spots.

### The PR description: the why

The diff tells you what changed, but not why. The agent can draft most of the description. I would keep one part for the human:

```text
## In my own words (no AI)
- How it works, in three sentences:
- Which alternative was rejected, and why:
- The first thing I would check if this fails in production:
```

It takes five minutes. If you don’t know what to write, you don’t understand the change yet.

### Documentation: for when nobody remembers

The PR explains one change. The documentation explains how they all fit together, and it is what you will look for a year from now. Keep a short decision log and an overview of the system in the repository, next to the code. The agent can draft a good part of it, but a person confirms the why. And don’t let it go stale: outdated documentation misleads the new teammate and also the agent, which will believe it without blinking.

## Should we force people to review?

This is where the easy part ends. GitHub can block a merge without an approval, but **you can force someone to click “Approve”, not to understand**. Do it badly and you get a “looks good to me” after twelve seconds and a false sense of control.

**For forcing it.** A 2026 [analysis of 40,214 PRs](https://arxiv.org/html/2601.18749v1) found that 78% of merged agent PRs were merged by whoever had opened them, against 58% of human ones. Fewer independent eyes, just when more code is arriving.

**Against.** Siddhant Khare tracked [almost 67,000 merged agent PRs](https://siddhantkhare.com/writing/what-happens-after-an-agent-pull-request-merges) for 28 days. The ones a person had reviewed did not clearly end up better than the rest, while passing continuous integration was associated with fewer problems. It doesn’t prove that reviewing is useless, but it suggests that approving is not the same as finding the faults.

**And then there is the traffic jam.** A [Harvard study with data from 655 companies](https://fion.ac/jellyfish.pdf) estimates that, a year after adopting agents, 36% more PRs are opened and the time from requesting a review to merging grows by 56%.

That bottleneck usually has a name: the senior engineer who reviews everyone else’s PRs. Whoever worked with the agent has at least followed the task and can review their own code. The senior comes in cold, and now gets far more of them. Even so, their eyes are worth a lot: they know the system and see what the author no longer sees. So I wouldn’t take them out of the loop. I would send them fewer PRs, and better prepared ones.

### My position: force the machines, trust the people

Automated checks are mandatory for everyone, no exceptions. Important PRs are reviewed by another person, but because the team has agreed to it and not because there is a lock in GitHub. A forced approval doesn’t guarantee that anyone understood anything, and it also spreads the blame: if two people approved it, it’s nobody’s fault.

Addy Osmani reaches similar conclusions in [Agentic Code Review](https://addyosmani.com/blog/agentic-code-review/): review according to risk, small PRs and a person who answers for every merge. What I add is the awkward question: whether that review is imposed or agreed.

Trusting people is not the same as looking away. These are the agreements I would propose to the team:

1. **No serious task starts without a specification.** Even if it is ten lines long.
2. **Whoever merges answers for the code.** “The agent did it” is not an answer. If your name is on it, you have to be able to explain it.
3. **“In my own words” is a habit, not a gate.** No bot blocks the PR if it’s missing. It helps you check that you understand the change, and it saves the next person from starting from scratch.
4. **Important PRs go through a senior.** Authentication, payments, personal data, migrations or architecture changes. They arrive with green checks, already reviewed by their author and with the risk areas pointed out. Better still if several people take turns.
5. **The rest can be reviewed after merging.** This is the “Show” in [Ship / Show / Ask](https://www.martinfowler.com/articles/ship-show-ask.html): you let people know, merge, and the conversation carries on without stopping anyone.
6. **PRs must be readable.** Ask the agent to split the work: nobody reads 3,000 lines properly on a Friday.

Put together, the path of a PR looks like this:

![Path of a PR: you specify the task, the agent writes code, a hook runs lint and tests, AI reviews it in another session, the author reads and explains, continuous integration runs and, if it is important, a senior reviews it before the merge](/images/agent-code-pr-flow-en.webp)

This has a price, and I’d rather say so. There will be PRs that nobody else reads, and some will go wrong. That is why trust needs a safety net: tests, small changes and a fast rollback. If your industry’s regulations require a second approval, you comply, full stop.

In that 2016 post I compared clean code to a surgeon washing their hands. It still holds: they do it because they are a professional, not because someone is watching them at the sink.

For me the red line is *vibe coding*: accepting code without reading it is bad practice. The agent can write the code or review yours, but before merging you need to have read it and worked on it until it is as if it were your own. Nobody has to force you. You do have to do it.

## How to tell if it works in six months

The goal was never to review more, but for the code to stay understandable. If we trust instead of forcing, checking it matters even more:

- **The one-month test.** Pick a random PR from a month ago and have the person responsible explain it in ten minutes, without preparation. If they can’t, the process failed, not them.
- **The second human.** For each critical module, are there at least two people who can change it without asking the agent how it works?
- **Fear of touching it.** If the team avoids certain parts or everything depends on one person, you have [cognitive debt](https://margaretstorey.com/blog/2026/02/09/cognitive-debt/), as Margaret-Anne Storey calls it.

If any of this fails, it’s time to talk about it and change the agreements, not to measure anyone by how many comments they leave on PRs.

Agents are going to write more and more code, and I’m fine with that. What we can’t delegate is knowing what we have put into production. Does your team force reviews or trust people? I’d like to hear how you are solving it.
