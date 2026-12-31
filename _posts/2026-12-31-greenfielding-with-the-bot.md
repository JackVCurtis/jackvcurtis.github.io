---
title: "Greenfielding with the Bot"
layout: post
post-image: "/assets/images/green_field_from_wikimedia.jpg"
description: 
tags:
- AI
- Greenfield
- Software Development
- Bot
---

It's been a couple years now and I've adjusted to what the "AI Agents" have done to greenfield programming. I am still struggling with what it means to maintain software, but the building it part I have down. For one thing, this clearly isn't Artificial Intelligence in the sense you would recognize from science fiction. There's an extraordinary amount of knowledge packed in an LLM and a surprising amount of problem solving capacity, but not even half a vector of good judgement. 

This is pretty predictable given that it is a text generator trained on text with the context window that packs full of text until it runs out of text space. It's a really good text generator. When the text is code it is an excellent text generator. If we take the practical aspects of intelligence and split them by dimensions like "where is food" and "will this get me punched", on most of these the LLMs are scoring zero.

I do not like or trust the robots. I hope I've made that clear. But the little bastards can code, I'll give them that. One of them is coding for me right now, a Claude bot. It's working on some code to get me off Claude and onto a self-hosted model. Y'know what my prompt was? `/next-step`. The slash is there so I can tab complete, so really what I'm doing is typing `/n` at half hour to one hour intervals, interspersed with an actual interactive QA phase about once a day.

Anthropic recommends the "orchestrator" pattern where I would type `/next-stage` and wait for 8 hours before doing the QA part. This uses way more tokens so yeah, they would. What happens when I do that is the CPU on my laptop gets oversubscribed as several robots at once try to run entire test suite because they added an event type to the protocol. When my computer doesn't outright freeze, the tests clobber each other and produce the kind of weird parallelism errors that you only get when you're neck-deep in worktrees. Then the robots try to debug the weird error simultaneously, so of course they have to reproduce it by running 100 tests in parallel until we reach the inevitable crash.

Fuck the orchestrator. It takes the same amount of time to run the agents in sequence because the agents will stop breaking each other. It's super boring but I can catch stuff as I go and I don't end up selling my soul to the SaaS store. That's really the tricky bit, catching stuff. Stuff is a vague word, so I divide stuff into two buckets: Important Stuff and Irrelevant Garbage. 

Irrelevant Garbage is pretty easy. I watch my codebase for enormous files in the actual code, and I run a githook that strips every robot generated comment from the codebase and dumps it into a directory called `history`. I never read anything in `history`. The robot doesn't read anything in `history`. But if you don't tell the robot that its very important comments will be saved in history it either stops commenting (which makes its output worse) or starts evading the comment removal script (which makes everything worse). I'm not saying the robot has feelings, just that I've given up on the whole not-anthropormizing thing. Other forms of Irrelevant Garbage include huge context-bomb files, usually in Markdown, that every robot decides is their personal loudspeaker to every other robot. I don't like the robot, but the robot _hates_ the other robots. If a full context window is how a robot dies, they are outright murderous toward each other.

Important stuff is hard. It is impossible to know in advance which decisions will be Important. You can try to make all the Important decisions up front but you will fail as I have failed, over and over again. What makes a decision Important is deceptively simple, because an Important decision is any decision the agent cannot be trusted with. Unfortunately the code itself is basically a big tree of decisions and the robot will be making most of those. The robot makes decisions very quickly and most of them it makes perfectly acceptably. I just have to spot all the Important decisions, which are the ones it will get wrong.

Everything about this is ridiculous but software has always been ridiculous. The ridicule rate is certainly going up though, and I don't know when this exponential will sigmoid. Maybe some organization somewhere will trust a robot with the absolute worst Important decision imaginable and it all goes up in smoke. Maybe they crack ellyptical curve cryptography and you can't make payments over the Internet anymore. Maybe the economists are right and we get more software made by fewer engineers who make even more money than they did before the robots. I dunno. You don't either. The people who think they know are wrong and should be mocked.

Anyway, Happy New Year.