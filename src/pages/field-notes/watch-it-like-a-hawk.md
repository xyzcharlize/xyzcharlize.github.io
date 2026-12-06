---
layout: ../../layouts/FieldNoteLayout.astro
title: "Field note: Watch it like a hawk — process debt in the age of AI-native development"
date: 2026-12-06
description: "A client asked me for an AI policy that can keep up. I didn't have one. Two talks from the frontier showed me why: most companies are building up process debt."
tags: [ai-native, software-delivery, verification, process-debt, ooda]
---

# Field note: Watch it like a hawk — process debt in the age of AI-native development

*December 2026. Notes from a conference talk, a podcast, and a question from a client that I couldn't answer. Claude interviewed me for this note and wrote one passage itself; it is marked.*

A client asked me recently if I knew a company in Switzerland whose AI policy lets it keep adapting at the speed of AI. A policy that doesn't block every new opportunity until the next approval round, but lets the company take it up while it still matters.

My answer was no. I don't know one.

The question stayed with me. Then I watched a conference talk and listened to a podcast from people who build software at the frontier, and I started to see why nobody has that policy. It's not that the policies are badly written. The thing that needs to adapt is not the document. It's the whole way we build software. Most companies are building up what I call **process debt**: every month their delivery process stays the same, the gap grows between how they build software and how software is now built. And like technical debt, it charges interest.

## What the frontier looks like

The first was [Lauren Tan's talk "All Code Is Slop (Except Mine)"](https://ai.engineer/code/2026/talks/lauren-tan) at the AI Engineer Code Summit in November. Lauren is a principal engineer at SpaceXSI. In 2024, she said, she'd go into work and review about three pull requests a day from her colleagues. Today it's more like 300 a day. Her team reports around 11,000 pull requests in a month, with a revert rate of about half a percent, and agents merge most of them on their own.

You can't read 300 pull requests a day. So her job changed, and she describes it with a picture I keep coming back to: *"your codebase is kind of like a garden."* Code is the biggest input agents learn from. Every workaround left lying around is a weed the next agent will copy, so keeping the garden clean is how you improve what agents produce tomorrow.

How does the gardener work? Lauren answers the question *"how do I trust my agents more?"* with an inverse pyramid of *"where to spend time on your agent's environment."* She calls it the poteto pyramid (she introduces herself as Potato). The arrow on her slide is cost: the further down a layer sits, the more it costs. So you put as much as possible into the wide, cheap layers at the top.

<figure class="sketch" aria-label="Sketch of Lauren Tan's poteto pyramid">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 410" width="100%" role="img" aria-labelledby="pyr-title">
    <title id="pyr-title">How do I trust my agents more? Lauren Tan's inverse pyramid, from widest to narrowest, with cost rising towards the bottom: codebase (good API design, architecture, refactoring); static analysis (lints, types, compilers, tests, CI); verification (formal, runtime); prose (rules, skills, AGENTS.md); human review.</title>
    <defs>
      <filter id="rough-pyr" x="-5%" y="-5%" width="110%" height="110%">
        <feTurbulence type="fractalNoise" baseFrequency="0.03" numOctaves="2" seed="5"/>
        <feDisplacementMap in="SourceGraphic" scale="3"/>
      </filter>
    </defs>
    <g filter="url(#rough-pyr)">
      <path d="M 70.0 30 L 600.0 30 L 547.0 104 L 123.0 104 Z" class="pf-1" fill="#d39a4a" fill-opacity="0.32" stroke="none"/>
      <path d="M 123.0 104 L 547.0 104 L 494.0 178 L 176.0 178 Z" class="pf-2" fill="#d39a4a" fill-opacity="0.2" stroke="none"/>
      <path d="M 176.0 178 L 494.0 178 L 441.0 252 L 229.0 252 Z" class="pf-3" fill="#5b7a9c" fill-opacity="0.35" stroke="none"/>
      <path d="M 229.0 252 L 441.0 252 L 388.0 326 L 282.0 326 Z" class="pf-4" fill="#ff2d78" fill-opacity="0.18" stroke="none"/>
      <path d="M 282.0 326 L 388.0 326 L 335 400 Z" class="pf-5" fill="#ff2d78" fill-opacity="0.32" stroke="none"/>
      <path d="M 123.0 104 L 547.0 104" class="sk-thin" fill="none" stroke="#8a94a3" stroke-width="1.6" stroke-linecap="round"/>
      <path d="M 176.0 178 L 494.0 178" class="sk-thin" fill="none" stroke="#8a94a3" stroke-width="1.6" stroke-linecap="round"/>
      <path d="M 229.0 252 L 441.0 252" class="sk-thin" fill="none" stroke="#8a94a3" stroke-width="1.6" stroke-linecap="round"/>
      <path d="M 282.0 326 L 388.0 326" class="sk-thin" fill="none" stroke="#8a94a3" stroke-width="1.6" stroke-linecap="round"/>
      <path d="M 70 30 L 600 30 L 335 400 Z" class="sk-axis" fill="none" stroke="#8a94a3" stroke-width="2.2" stroke-linejoin="round"/>
      <path d="M 52 34 L 52 398 M 45 386 L 52 399 L 59 386" class="sk-axis" fill="none" stroke="#8a94a3" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M 455 290 C 430 292, 410 292, 392 289" class="sk-thin" fill="none" stroke="#8a94a3" stroke-width="1.6" stroke-linecap="round"/>
    </g>
    <text x="335" y="63" text-anchor="middle" class="sk-label sk-big" fill="#8a94a3" font-size="21" font-weight="700" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive">codebase</text>
    <text x="335" y="86" text-anchor="middle" class="sk-label sk-small" fill="#8a94a3" font-size="15" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive">good API design, architecture, refactoring</text>
    <text x="335" y="137" text-anchor="middle" class="sk-label sk-big" fill="#8a94a3" font-size="21" font-weight="700" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive">static analysis</text>
    <text x="335" y="160" text-anchor="middle" class="sk-label sk-small" fill="#8a94a3" font-size="15" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive">lints, types, compilers, tests, CI</text>
    <text x="335" y="211" text-anchor="middle" class="sk-label sk-big" fill="#8a94a3" font-size="21" font-weight="700" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive">verification</text>
    <text x="335" y="234" text-anchor="middle" class="sk-label sk-small" fill="#8a94a3" font-size="15" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive">formal, runtime</text>
    <text x="335" y="287" text-anchor="middle" class="sk-label sk-big" fill="#8a94a3" font-size="21" font-weight="700" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive">prose</text>
    <text x="462" y="295" text-anchor="start" class="sk-label sk-small" fill="#8a94a3" font-size="15" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive">rules, skills, AGENTS.md</text>
    <text x="335" y="344" text-anchor="middle" class="sk-label sk-mid" fill="#8a94a3" font-size="16" font-weight="700" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive">human</text>
    <text x="335" y="361" text-anchor="middle" class="sk-label sk-mid" fill="#8a94a3" font-size="16" font-weight="700" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive">review</text>
    <text x="42" y="220" text-anchor="end" class="sk-label sk-small" fill="#8a94a3" font-size="15" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive">cost</text>
  </svg>
  <figcaption>"How do I trust my agents more?" My sketch of Lauren Tan's poteto pyramid, after her slide. The further down, the higher the cost.</figcaption>
</figure>

The first two layers are deterministic: the codebase itself and static analysis shape what agents can produce, cheaply and on every change. Verification at runtime and formal verification check whether the agent understood what you wanted. Prose, meaning rules, skills and an `AGENTS.md` file, is kept for *"things that require judgment."* Human review sits at the tip: the most expensive layer, and the one that scales worst when 300 pull requests arrive in a day. Her rule: *"whenever you're correcting your agent, think about how you can make that a deterministic check."*

Verification is where the tokens go. Lauren cited a tweet from Cindy, who says that 70% of her daily tokens now go into verification, and added that this *"tracks with what I see as well."* It matches my experience too. Verification is the hardest part of AI-native development, and the most important one.

The second was [Jacob Sansbury on The a16z Show](https://podcasts.apple.com/ch/podcast/the-a16z-show/id842818711?l=en-GB&i=1000805037643). Jacob founded [Spawn](https://spawn.co/about), *"a place to make multiplayer games by talking."* You describe a game, and Savi, Spawn's AI agent, builds it with you while you and other people are already playing it. You change the world, the rules and the mechanics in conversation and feel right away what's fun. The episode title says it: making the game becomes the game.

What fascinates me is how Spawn ships. *"A push to main reaches every room open on main with no build and no deploy,"* usually within seconds. Spawn didn't make its release process faster. For game changes it deleted the release step. A change goes live in the world people are playing in, while they play. The company behind it is [*"a team of under 10."*](https://spawn.co/) Agents handle work across engineering, support and operations. Savi even passes on to the team the features players keep wishing for, so the feedback is built into the product rather than collected in a survey once a quarter. The humans decide which problems are worth solving.

What I took from Jacob is that agents observe and act continuously, and the system stays stable *because* that loop keeps running. If you stop it, the system degrades.

## The loop has a name

That loop is old. The US Air Force colonel and fighter pilot John Boyd called it the [OODA loop](https://en.wikipedia.org/wiki/OODA_loop): *observe, orient, decide, act*. You observe what's happening, make sense of it with what you know, decide, act, and then observe what your action changed. Boyd's point was tempo. Whoever runs through the loop faster wins, because the slower side keeps reacting to a situation that no longer exists.

Put Lauren and Jacob side by side and you see two halves of the same loop. The **gardener** shapes the system so the next round grows better. The **hawk** circles over production, sees what breaks and fixes it. And things will break. Stability doesn't come from preventing every failure. It comes from noticing and fixing faster than the damage spreads. That's active management. It isn't "audit once and then it's fine." If the hawk stops circling, the system becomes unavailable or stops doing what's expected, data leaks, agents lose context, and production stops being reliable.

Spawn adds one nuance I like. Creators may not leave an agent working unattended all night or for a week: *"If you're not there, it shouldn't be running."* Continuous doesn't mean unattended. The loop runs, and someone watches it.

## Where most companies are

Then I look at the companies I work with.

"Continuous" is a word CI/CD has worn out. Almost everyone has a pipeline, and almost everyone now has AI that writes code. The [latest DX report](https://getdx.com/report/state-of-ai-impact-in-engineering-q3-report/), published in October 2026 and drawing on data from more than 500 companies, shows what happens next. Median weekly pull request throughput per developer rose **75.5%** in a year. Organisations with high AI code generation wait **105% longer** for a first review than those with low levels. DX's own summary: *"Review capacity hasn't kept pace with authoring capacity."*

The [quarter before](https://getdx.com/report/state-of-ai-impact-in-engineering-q2-report/), DX put it even more plainly: *"AI is making individual tasks faster, but the surrounding system is absorbing the slack."* Deployment frequency went up, but mostly in small organisations with fewer than 100 engineers and in tech-sector teams. The share of time spent building new features instead of maintaining old ones stayed essentially flat.

So the agents got faster and the process didn't. The code waits for the same reviews, the same sign-offs, the same release windows. That isn't the top tech companies, of course. It's the many enterprises whose delivery process was designed for a different speed. Spawn, with fewer than ten people, is on the right side of that line. Most of the companies I work with aren't.

In those companies the pipeline only moves when a person changes something. Between commits nothing happens, and the system quietly ages: dependencies get older, vulnerabilities get published, the world moves on. The AI-native loop runs the other way: observe, orient, decide, act, and again, whether or not anyone pushed a commit.

Governance runs at the same pace as delivery. Tool approvals and modernisations go through a process where the steering committee meets once a quarter, sometimes twice a year. Picture a company that filed one request to bring MCP into its development process (MCP is the protocol that connects agents to tools and data) and a second request for skills (written instructions an agent loads when a task needs them). Six weeks later, MCP got an official [Skills Extension](https://modelcontextprotocol.io/seps/2640-skills-extension): MCP servers can now deliver skills. Two requests are waiting in the queue for something that has partly become one. On Spawn, a creator connects their own coding agent by typing `/agent` in the chat. That's one command, not a steering committee.

The other side's loop is getting faster too. The day before I wrote this, Anthropic and OpenAI published a [joint statement](https://www.anthropic.com/news/joint-statement-cryptography): while testing unreleased models, researchers at both companies *"found weaknesses in some of the cryptography that protects the internet."* They say it's not an immediate threat to the public. They're still moving their own post-quantum migration from *"several years out to the first half of 2027."* Security assumptions that held for decades can now expire in months. In Boyd's terms, an organisation that reviews its security once a year is reacting to a situation that no longer exists.

## Process debt

Review queues that grow with every agent, steering committees that meet twice a year, security checks on an annual cycle: that's process debt. Everyone knows technical debt: you take a shortcut now and pay interest later, until the interest eats the roadmap. Process debt works the same way, and it's organisational debt as much as technical debt. But the interest is different. It's paid in risk: outages, breaches, and agents producing more mess faster than people can review it.

<figure class="sketch" aria-label="Sketch: process debt grows as the gap between how software is built now and your process">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img" aria-labelledby="debt-title">
    <title id="debt-title">How software is built now rises steeply over time. Your process rises in small steps at each approval round. The growing gap between them is process debt.</title>
    <defs>
      <filter id="rough" x="-5%" y="-5%" width="110%" height="110%">
        <feTurbulence type="fractalNoise" baseFrequency="0.03" numOctaves="2" seed="3"/>
        <feDisplacementMap in="SourceGraphic" scale="3"/>
      </filter>
      <pattern id="hatch" width="9" height="9" patternUnits="userSpaceOnUse" patternTransform="rotate(35)">
        <line x1="0" y1="0" x2="0" y2="9" class="sk-hatch" stroke="#ff2d78" stroke-opacity="0.45" stroke-width="1.4"/>
      </pattern>
    </defs>
    <g filter="url(#rough)">
      <path d="M 70.0 290.0 L 82.2 289.2 L 94.5 288.2 L 106.8 287.2 L 119.0 286.2 L 131.2 285.0 L 143.5 283.7 L 155.8 282.3 L 168.0 280.9 L 180.2 279.2 L 192.5 277.5 L 204.8 275.6 L 217.0 273.6 L 229.2 271.3 L 241.5 268.9 L 253.8 266.3 L 266.0 263.5 L 278.2 260.5 L 290.5 257.2 L 302.8 253.6 L 315.0 249.7 L 327.2 245.5 L 339.5 240.9 L 351.8 236.0 L 364.0 230.6 L 376.2 224.8 L 388.5 218.6 L 400.8 211.8 L 413.0 204.4 L 425.2 196.4 L 437.5 187.8 L 449.8 178.4 L 462.0 168.3 L 474.2 157.3 L 486.5 145.4 L 498.8 132.5 L 511.0 118.5 L 523.2 103.4 L 535.5 87.0 L 547.8 69.2 L 560.0 50.0 L 560 270 L 400 270 L 400 279 L 230 279 L 230 288 L 70 288 Z" fill="url(#hatch)" stroke="none"/>
      <path d="M 70 30 L 70 290 L 600 290" class="sk-axis" fill="none" stroke="#8a94a3" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M 64 40 L 70 28 L 76 40 M 590 284 L 602 290 L 590 296" class="sk-axis" fill="none" stroke="#8a94a3" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M 70.0 290.0 L 82.2 289.2 L 94.5 288.2 L 106.8 287.2 L 119.0 286.2 L 131.2 285.0 L 143.5 283.7 L 155.8 282.3 L 168.0 280.9 L 180.2 279.2 L 192.5 277.5 L 204.8 275.6 L 217.0 273.6 L 229.2 271.3 L 241.5 268.9 L 253.8 266.3 L 266.0 263.5 L 278.2 260.5 L 290.5 257.2 L 302.8 253.6 L 315.0 249.7 L 327.2 245.5 L 339.5 240.9 L 351.8 236.0 L 364.0 230.6 L 376.2 224.8 L 388.5 218.6 L 400.8 211.8 L 413.0 204.4 L 425.2 196.4 L 437.5 187.8 L 449.8 178.4 L 462.0 168.3 L 474.2 157.3 L 486.5 145.4 L 498.8 132.5 L 511.0 118.5 L 523.2 103.4 L 535.5 87.0 L 547.8 69.2 L 560.0 50.0" class="sk-fast" fill="none" stroke="#d39a4a" stroke-width="3.2" stroke-linecap="round"/>
      <path d="M 70 288 L 230 288 L 230 279 L 400 279 L 400 270 L 560 270" class="sk-slow" fill="none" stroke="#ff2d78" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M 230 295 L 230 303 M 400 295 L 400 303" class="sk-thin" fill="none" stroke="#8a94a3" stroke-width="1.6" stroke-linecap="round"/>
    </g>
    <text x="540" y="34" class="sk-label sk-fast-text" fill="#d39a4a" font-size="17" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive" text-anchor="end">how software is built now</text>
    <text x="552" y="264" class="sk-label sk-slow-text" fill="#ff2d78" font-size="17" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive" text-anchor="end">your process</text>
    <text x="556" y="216" class="sk-label sk-big" fill="#8a94a3" font-size="22" font-weight="700" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive" text-anchor="end">process debt</text>
    <text x="556" y="240" class="sk-label sk-small" fill="#8a94a3" font-size="15" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive" text-anchor="end">the interest: risk</text>
    <text x="315" y="322" class="sk-label sk-small" fill="#8a94a3" font-size="15" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive" text-anchor="middle">approval rounds</text>
    <text x="600" y="322" class="sk-label sk-small" fill="#8a94a3" font-size="15" font-family="Bradley Hand, Segoe Print, Comic Sans MS, cursive" text-anchor="end">time</text>
  </svg>
  <figcaption>The gap is the debt. Every month the process stays the same, it gets wider.</figcaption>
</figure>

Technical debt slows you down. Process debt puts you at risk.

## Why there's no adaptable policy

So back to my client's question. I think there's no adaptable AI policy because the part that has to adapt can't be written once and filed. I looked again for this note. The closest public example I found is the Canton of Fribourg's directive on generative AI, which [covers inventory, risk classification, testing and monitoring](https://practiceguides.chambers.com/practice-guides/artificial-intelligence-2026/switzerland/trends-and-developments). That's a good start, but it's still a directive. Switzerland has [no horizontal AI law yet](https://www.sidd.swiss/en/insights/ai-regulation-switzerland/), and the company guidance I found recommends inventories, registers and tiered approvals. Those are useful tools, but they don't change on their own.

Governance can't be a document that holds for five years. It has to provide guardrails and enablement from a different place. I asked Claude, which interviewed me for this note, where it thinks that place is. *Its answer:* Governance moves into the loop. First, into the top of Lauren's pyramid: policies become checks the system runs on every change, such as permission boundaries for agents, dependency and cryptography rules, and required evidence that a change works. A policy you can't run is a hope, not a guardrail. Second, governance watches the loop instead of auditing it once a year: revert rates, verification coverage, what agents merged on their own, which new vulnerabilities touch which systems. Third, it becomes a paved road rather than a gate. The fastest way to get a guardrail followed is to make it the easiest path. The people who govern have to become gardeners too.

Spawn already works this way. Its rule about unattended agents isn't in a policy document. It's in the product.

## Where to start: the slowest link

None of this needs a transformation programme to begin. Start with the slowest piece in your chain. Ask a colleague over coffee where you lose the most time and the most energy, and what you'd need to drop to speed up. Here are some questions to take along, using the images from this note:

**Ask leadership first**
- Anthropic and OpenAI are moving their own post-quantum migration to the first half of 2027. Do you know where your systems rely on today's cryptography, and could your process replace it by then?

**Find the slowest link**
- From idea to a user actually using it: where does work *wait* the longest? Not where it's worked on, where it sits.
- Which approval or sign-off have you never seen refused? Spawn asked whether it needed a release step at all.

**Check the pyramid**
- When someone, human or agent, makes the same mistake twice, do you add a warning or a rule, or a check that fails automatically?
- Does your PR show evidence that the change works, or just the change itself?

**Ask the hawk**
- If something broke in production at 2 a.m., who would notice first: you, or a customer?
- How long does it take from a published vulnerability to a patched production system?

**Walk the garden**
- What's the nastiest weed in your code, the workaround you'd hate to see an agent copy 300 times this month?

**Clear the toil**
- Which repetitive, manual work have you put off for years because automating it was too expensive? Dependency upgrades, migrations, flaky tests, missing docs. With agents, much of it now costs an afternoon, not a project.

**Time your loop**
- How long does it take to approve a new tool, such as an MCP server or a skill? Is that longer than it takes the tool itself to change?
- What did you decide about AI tools six months ago that is no longer true?

The answers show you where your process debt sits. Pay down the most expensive part first, then ask again. It's a loop too.

## Maybe the policy never comes

My answer to my client is still no. And maybe the question itself carries an assumption: that we need a policy before we can act in the age of AI. In Europe we like our policies.

But maybe that policy never comes, because the rules don't belong in a document. They belong in the system itself: **policy as code**, rules the system checks automatically on every change. Like Lauren's lint rules, or Spawn's rule that no agent runs when nobody is there.

So I'd ask a different question. Not "who has a policy that keeps up?" but "which of our rules could the system enforce today?" If you've found good answers to that one, let me know.

## Sources

- Lauren Tan, ["All Code Is Slop (Except Mine)"](https://ai.engineer/code/2026/talks/lauren-tan), AI Engineer Code Summit, 11 November 2026. Summary by Linghao Zhang: [The 5 Best Talks from AIE Code Summit 2026](https://linghao.io/posts/aie-code-summit-2026-best-talks).
- Transcript of Lauren's talk: [SozAI](https://sozai.app/transcript/all-code-is-slop-lauren-tan-spacexsi/).
- Jacob Sansbury on The a16z Show: ["What Happens When Making the Game Becomes the Game? | Spawn"](https://podcasts.apple.com/ch/podcast/the-a16z-show/id842818711?l=en-GB&i=1000805037643), 1 December 2026.
- Spawn, [spawn.co](https://spawn.co/) and [About Spawn](https://spawn.co/about).
- [OODA loop](https://en.wikipedia.org/wiki/OODA_loop), Wikipedia.
- DX, [State of AI Impact in Engineering: Q3 Report](https://getdx.com/report/state-of-ai-impact-in-engineering-q3-report/) (October 2026) and [Q2 Report](https://getdx.com/report/state-of-ai-impact-in-engineering-q2-report/); blog post [The gap between code velocity and trust is growing](https://getdx.com/blog/the-gap-between-code-velocity-and-trust-is-growing/).
- Anthropic and OpenAI, [Joint statement on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography), 5 December 2026.
- Model Context Protocol, [SEP-2640: Skills Extension](https://modelcontextprotocol.io/seps/2640-skills-extension).
- Chambers, [Artificial Intelligence 2026 – Switzerland](https://practiceguides.chambers.com/practice-guides/artificial-intelligence-2026/switzerland/trends-and-developments); SIDD, [AI Regulation Switzerland, 2026 Status and Outlook](https://www.sidd.swiss/en/insights/ai-regulation-switzerland/).
