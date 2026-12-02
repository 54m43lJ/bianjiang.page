---
title: "The Anti-Superagent - Why AI Agents Will Never Be Useful"
date: 2026-12-02
summary: "After DeepSeek published their dsh-superagent framework, I was very excited for yet another major breakthrough. But, something feels wrong in the back of my head. Finally, I've been able to pinpoint the source of my worries and share them with you."
---


## The Superagent

For those who are not familiar, I am talking about this prototype published by the DeepSeek team: [link](https://github.com/deepseek-ai/dsh-superagent-prototype)

It has an assortment of documents with lengthy pages, so I recommend save reading it later in your free time. For the purpose of this blog, you only need to know their core philosophy:  

> **Take as little human attention as possible, and give as much value as possible.**

At face value it is a very attractive manifesto. Let AI do all the work, we humans just lay back and enjoy our lives. Isn't that amazing?

## The Reality

But that's just wishful thinking. And I regret to inform you, that it's all downhill from there. 

To start off strong, you should know that AI coding is not *autonomous*, and may never be. What AI does is taking the easy part out of your work like a greedy goblin, and leave all the challenges to you. Don't take my word for it; hear it from Simon Wilson, a seasoned developer, in this [podcast](https://www.youtube.com/watch?v=izuAcwXLDso) he did. TL;DR: **AI can't just take entire workload off your shoulders. In reality, it just raised the threshold and made your job even more challenging.** In my opinion this problem will be inherent to any AI solution, and can never be solved, because anything built on LLMs are categorically limited to what the models are capable of. To be clear:

- AI is a **tool**. And like any tool, it always replaces the easiest and the most tedious part of the job, and slowly makes its way up.
- Healthy intellectual work requires **downtime** to recover. AI is doing the exact opposite: it eliminates the downtime between each thinking/decision-making. You feel "productive", but you really are just draining yourself dry quicker and paying the price later.

Then, to make things worse, I can confidently tell you that AI can never be trusted. 

1. LLM is, by definition, a probability machine. Therefore, no matter how slim the chance of failure, you will win (or lose) the lottery eventually and fail. Even worse, this failure is **unpredictable**, it's impossible to anticipate when or what will fail. If you still feel confused, you can research **Markov Chain** by yourself, then have someone explain this meme to you:

   {{< figure src="meme.webp" alt="Normal people versus mathematicians meme about independent events" >}}

2. AI will never be able to be accountable for its outputs. I'm not going to explain why. If you want to argue, tell it to the lawyers at your door when the app you shipped was hacked and leaked the credit card info of every user.

In other words, in no foreseeable future will AI be able to produce anything by itself. And according to economy 101, value only arises from the product, not the other way around. Thus we can conclude that: **AI by itself has zero value**.

Finally, understand that "coding is solved" is just a cunning marketing scheme mean to misdirect your attention. Even before AI code was this big, it is well known that maybe 20% of a developer's time is spent on coding on a good day. The bottleneck had always been lying elsewhere. The alignment meetings, the testing and refactoring, the prototyping and feasibility studies, they are the ones that could use some AI, instead of mere *coding*. And the word "coding" here can be replaced with any productive work. During collaborations, it is always *communication* and *coordination* that slows the process down, not actual *working*. In other words: we have solved nothing.

## The Anti-Superagent

But are we doomed to fail? Not quite. Here I give you a way out, I call it the anti-superagent pattern.

Let me lay down the premises first:

- Work can be divided into 2 types: manual labor and intellectual work.
- If we model the two types in terms of congnitive load over time, manual labor is a steady line, and intellectual work will be very tall peaks with zero load in between.

  {{< figure src="quadrant-smooth.svg" alt="Manual labor cognitive load over time" title="During manual labor" >}}

  {{< figure src="quadrant-peaks.svg" alt="Intellectual work cognitive load over time" title="During intellectual work" >}}

- Instictively, human brain always prefers the manual labor over intellectual work. proof: doomscrolling.
- The industrial world has already went through a transformation from Waterfall to **Agile**. It is very safe to say, that during the production of anything, Agile is objectively better than any other existing processes, very few exceptions apply.


Thus, the only way to make AI work is:

1. Smooth out the peaks
2. Be agile and iterate quickly

In practice, I use a methodology like this when developing:

- Define a documentation standard. Documentation locks in completed work and prevents regressions in future development.
- Focus on the core feature and ship an MVP as the starting point. Keep requirements minimal: skip the GUI if you can, avoid complex branches and fallbacks if you can, and just get the critical path working.
- Proactively surface new ideas and bugs. Collect them in a list and feed them to the agent as a queue.
- Don't waste time on a single requirement (I recommend no more than five rounds of conversation). If a requirement is taking too long, the problem is 100% with the requirement itself. Either break it down and redo it, or put the improvement or fix back into the queue as a new requirement.
- Stop spec-driven development. Code comes first, spec comes later. Specs are just "memory" for your agents and occasional peer-review.

Sadly, I am only proposing a new philosophy. I have no idea what the final agent will look like. That is up to you and rest of the world to figure out. For now, I only urge you to try it out and feel the difference when working on your next project.

Alternatively, check out some of my pet projects: [LycheePlayer](https://github.com/54m43lJ/LycheePlayer) [voime](https://github.com/54m43lJ/voime) [BreadKnife](https://github.com/54m43lJ/BreadKnife). You can even see how my methodology has evolved over time, if you want to trace how I came to these conclusions.

## Epilogue

Just as a illustration to the naivete of the average user, I saw the other day someone claiming "AI will soon be able to replace workers on the assembly line and entry level jobs will be no more!" because OpenAI used their model on some robots. In all fairness, I think the fault lies not with the poor laymen, but the AI "gurus" trying to advertise LLM as this omnipotent sentient being better and faster than human in every way. I deeply *despise* these marketing tactics. Hate me all you want, but if I have any say, we should make marketing illegal and put all of the marketing people out of work. And that includes all these big CEOs making big claims and pretty lies on stage too, don't think you're immune because your title doesn't have the word *marketing* in it.