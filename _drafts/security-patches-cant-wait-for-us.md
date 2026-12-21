---
layout: post
title: "Security Patches Can't Wait for Us Anymore"
categories: [tech, ai, security]
---

Attackers now move at machine speed. Most of our patching still moves at human speed, one PR and one reviewer at a time. That gap is where we get hurt.

<!--more-->

My team owns more than 70 systems. That's not unusual any more. Services get split, small tools pile up, and old systems stay alive long after the people who wrote them have moved on. Every one of those systems has dependencies, and every dependency gets security advisories.

So every week a stack of dependency bump PRs lands in our queue. Each one wants someone to pull it down, check that the build is green, maybe click around a bit, approve and merge. On a quiet week that's a chore. On a week with a nasty CVE in a popular library, it's a race we are not set up to win.

This post is about why I think we have to stop treating every security patch as something a human must hand-carry to production, and what I'd like to try instead.

## Attackers got faster, a lot faster

Mandiant has tracked "time-to-exploit", the average gap between a vulnerability being disclosed and it being exploited in the wild, for several years. In their [2023 analysis](https://cloud.google.com/blog/topics/threat-intelligence/time-to-exploit-trends-2023) the number went like this:

| Period | Average time-to-exploit |
|---|---|
| 2018 to 2019 | 63 days |
| 2020 to early 2021 | 44 days |
| 2021 to 2022 | 32 days |
| 2023 | 5 days |

Five days. And Mandiant says their own numbers are conservative, because they use the first *reported* exploitation date.

It hasn't slowed down. VulnCheck's [first half of 2025 report](https://www.vulncheck.com/blog/state-of-exploitation-1h-2025) found that 32.1% of known exploited vulnerabilities had evidence of exploitation on or before the day the CVE was published. For about a third of these bugs there is no "after disclosure" window at all.

Then AI joined in. In November 2025 Anthropic [published a report](https://www.anthropic.com/news/disrupting-AI-espionage) on a state-sponsored group that used an AI coding agent to run most of an intrusion campaign against around thirty organisations. By their estimate the AI did 80 to 90% of the work, including reconnaissance, writing exploit code and harvesting credentials, with humans stepping in at a handful of decision points. The same work that used to need a team of skilled people now needs a few prompts.

So the attacker side has three things going for it. Exploits appear within days. Some appear before the CVE does. And writing one keeps getting cheaper.

## We can't review our way out of this

Here's the maths on our side. Say a widely used library ships a fix. It's a transitive dependency in 40 of our 70 systems. Dependabot or Renovate opens 40 PRs within the hour. That part is already automated.

Then the humans start. For each PR someone has to:

1. open it and read the diff (usually a lockfile, sometimes a major version bump)
2. wait for CI
3. decide whether green CI is enough, or whether to test something by hand
4. approve, merge, and watch the deploy

Even at 15 minutes each, that's 10 hours of focused engineer time for one advisory. And there's never only one advisory. In practice the PRs sit. Some get merged the same day, most within a week or two, and a few rot until someone notices the system is three majors behind and the upgrade is now a project.

Every day a patch sits unmerged is a day the system runs with a known hole. Five days is the attacker's average. <!-- TODO: our real median time-to-merge for security PRs, if we can share it --> Ours is a lot longer than that.

The answer isn't "engineers should try harder". Nobody can keep up with that by hand, and a reviewer approving their thirtieth lockfile bump of the day isn't reviewing anything. They're clicking.

Randy Shoup made the same point at YOW! Melbourne 2026 in his talk [Back to Fundamentals: With Models, Modularity Matters More](https://yowcon.com/melbourne-2026/sessions/4278/back-to-fundamentals-with-models-modularity-matters-more). His line was that teams "cannot produce code at machine speed, and continue to evaluate code at human speed." He was talking about AI-written code, but dependency bots have been producing code at machine speed for years. Security patches are where the review bottleneck costs the most.

## What has to be true to merge without a human

If we want patches merged in hours, not weeks, two things need to hold.

**Tests have to carry the confidence.** If the only thing standing between a dependency bump and production is a person eyeballing it, we've already lost. The test suite has to be good enough that green means "safe to ship" for this kind of change. That means real integration tests, contract tests where systems talk to each other, and a deployment pipeline that can roll back on its own when health checks fail. None of that is new. It's continuous delivery, and the same fundamentals Shoup was talking about. What's new is how much the lack of it now costs.

**Review has to be spent where it matters.** Not every system carries the same risk, so not every PR needs the same attention.

## Risk-based review

I'd sort systems into tiers based on what breaks if a bad change gets through. Something like:

- **High.** Handles money, auth, personal data, or sits on the critical path for customers. A bad merge here is an incident.
- **Medium.** Customer-facing but degrades gracefully, or internal tools many people depend on.
- **Low.** Internal tools, batch jobs that can be re-run, systems with few users and easy rollback.

The exact names and lines don't matter much. What matters is that each team writes them down once, per system, so the decision isn't remade on every PR.

Then the review rule follows from the tier:

- A security patch to a low-tier system with green CI merges automatically.
- A medium-tier system merges automatically if the change is small (patch or minor version, no new transitive dependencies) and CI is green. Anything bigger gets a human.
- A high-tier system always gets a human, but that human now has time, because they aren't wading through 30 low-risk bumps first.

This flips the default. Today every PR waits for a person, and the important ones sit in the same queue as the trivial ones. With tiers, people only see the PRs where their judgement changes the outcome.

The [Agentic AI and Code Reviews](https://reader.itrevolution.com/read/agentic-ai-and-code-reviews) paper from IT Revolution (Shoup is one of the authors) says the rule that every change gets a human review "has stopped being sustainable". I agree. But teams also don't want subtly wrong code merged with nobody watching. Risk tiers are how I'd square that: drop the review where being wrong is cheap, keep it where being wrong is expensive.

## Where static rules run out

Tiers plus version rules get you a long way. But they're blunt.

A "patch" version bump can still change behaviour. Library authors don't always follow semver. A low-tier system can quietly become a dependency of a high-tier one. A lockfile diff can pull in a brand new transitive package that nobody has heard of, which is exactly what a supply chain attack looks like. And a medium-tier PR that's "too big" by the rules might be a perfectly safe bump to a dev-only tool.

You can keep adding rules. At some point the rules become their own system that nobody understands.

## The idea: let an agent decide who needs to look

This is the part I'd like to build. It's only an idea at this stage, and I'll write up the technical design separately once I've had a go at it.

The rough shape: an LLM-based agent looks at each security patch PR, along with what it can learn about the change and the system. That means the tier, the diff, the changelog and release notes of the upgraded package, the CI results, and what depends on the system. It decides one thing: does a human need to look at this?

If no, it approves the PR, leaves a short written reason, and the normal pipeline merges and deploys it. If yes, it routes the PR to a person and says what it's worried about, so the reviewer starts with a question instead of a blank diff.

A few rules I'd hold it to from day one:

- **It can only say "safe" in the direction of less risk.** The agent can escalate anything to a human. It can't override a tier rule that says a human must look.
- **It shows its reasoning.** Every auto-approval leaves a comment explaining why. If we can't audit its decisions, we can't trust them.
- **Tests still gate the merge.** The agent replaces the human click, not CI.
- **Rollback is automatic.** If a merged patch breaks health checks, the pipeline reverts first and asks questions later.

There's an obvious risk here, and I [wrote about it a few days ago]({% post_url 2026-12-18-the-early-exit-you-didnt-know-you-depended-on %}). AI tends to be right about the context it can see and wrong about the context it can't. An agent judging a dependency bump will only see what we give it. A lot of the design work will go into what that context is, and into being honest about where the agent should simply say "I don't know, ask a human".

## Why now

Every team I know already runs Dependabot or Renovate. Raising the PR was automated years ago. Getting it reviewed and merged is the bit we left to people, and it worked while attackers took weeks.

They don't take weeks any more. I'd rather make the merge decision fast and careful on purpose than keep making it slowly and carelessly by default.

If your team has tried something like this, auto-merging security patches or tiering systems for review, I'd like to hear what worked and what bit you.
