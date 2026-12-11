---
title: "On Deliberate Practice"
date: 2026-12-10T21:30:11+01:00
draft: false
tags: [ "learning", "practice", "artificial intelligence" ]
---

Since starting work at the newest gig, I've gone from ~0 LLM use to lots and lots and lots of LLM use.

While I'm not full on YOLO mode vibe coding (I'm reviewing all the agentic output before sending it to peers), actually writing code or config entirely by hand is definitely a rarity in a professional context.[^1]

The robots are definitely a productivity win, but notably I find that they are most useful to me when they're doing mechanical things in domains I know very well. The utility of their output (to me) is very strongly correlated with my knowledge of the underlying subject matter, which is effectively a proxy for "how quickly and confidently can I review the output and either approve it or correct the robot".

An interesting feedback loop here:

- AI coding assitants are most useful to those with expertise.
- Expertise degrades with lack of use.
- AI usage at work reduces the time you spend practicing your craft in the day job.
- ... uh oh.

A more entertaining formulation of this can be found [here](https://youtu.be/cQehN91xzb0).

# Why retain skills at all?

Personal pride/stubbornness is part of it.

Pragmatically - I work somewhere which makes heavy use of its own agentic coding product. I'm oncall for "core infrastructure". When I'm getting paged, there's a non-trivial chance that product is a bit knackered. Some people hedge against that with local models - my approach is "I can debug infrastructure with credentials, a terminal, some knowledge, and the scientific method".

Strategically, the previous utility argument still holds true. I'd like to be able to make *efficient* use of tokens, and not be a [meat proxy]. And from a long term perspective: I may not always work somewhere that offers to subsidise token spend for work purposes. Should that happen, I'd like to remember how computers work and actually be able to do the job.

So, we're left with a problem. How does one retain skill?

# Practice

Seredipitously, I recently ended up getting linked to Mike Acton's classic [CppCon talk] on Data Oriented Design. It's great, as are all his talks[^2], which led me down a rabbit hole of watching/listening to a bunch more of them. One of them is a recording of an internal talk he gave at Insomniac Games. The entire thing is worth watching, but of particular relevance is the [section] on deliberate practice.

There are various writeups and interpretations of this approach to practice - here's [one].

tl;dr:
- Maintaining skill takes deliberate practice
- Doing your day job is not practice
- Practice should be achievable for an experienced professional in bursts of 30 minutes

For a programmer:
- Pick an area you want to improve in.
- Spend 30 minutes working towards a goal in that area.
- At the end, **delete your practice code**.
   - The craft is the point - the output doesn't matter.
- Repeat the same or similar exercises N times a week until you're comfortable with what you can achieve in 30 minutes.

# What am I practicing

For right now, I'm repeatedly solving the [1 billion row challenge][1BRC]. Initially, I'm doing it in [Go] - when I get comfortable/bored, I'll change problems and/or languages. (See below.)

# How am I practicing?

The thing I'm trying to do is retain my ability to actually understand computers, networks, code, etc.

So some additional rules for me:

- The practice should start as offline, using only language reference docs (and test cases for the problem, if applicable)
- Web search is acceptable if I'm blocked for a couple of minutes.
  - If I have to resort to online resources, absolutely no LLMs (including in search results[^3]).

It turns out that golang is really nice for this, because `go doc -http` still works (though it depends on a package outside stdlib these days).

For future languages which don't have similar inbuilt offline docs, I'll use [DevDocs] as my primary reference.

# How's it going?

We're on day... 3? 4? And I can comfortably write a naive implementation 1BRC in 30 minutes. It takes 2+ minutes to run on the full dataset, because it allocates all the Strings - working on getting to the point where I can just work with the underlying byte slice without constantly referring back to docs.

I'll report back in again in a few months.

# Future topics

## Languages/tech
- vanilla.js
- node.js
- Next.js
- C
- Zig
- Rust
- HTMX

## Problem spaces
- HTTP server from scratch
- Reimplement a bunch of base Unix utilites
- Move the blog from Hugo to ${SOMETHING} (Bare HTML + CSS? Maybe some HTMX later?)
- Rustlings/Ziglings
- Advent of Code

[meat proxy]: https://meatproxy.me
[CppCon talk]: https://youtu.be/92KFSD3ObrY
[section]: https://youtu.be/4B00hV3wmMY?t=769
[one]: https://www.gdquest.com/tutorial/getting-started/learn-to/practice/
[1BRC]: https://www.morling.dev/blog/one-billion-row-challenge/
[Go]: https://golang.org/
[DevDocs]: https://devdocs.io/

[^1]: I still write all my communications to other humans (or say "my agent says" when I'm dumping output to someone else). We'll see how long I can hold that line.
[^2]: [this one](https://youtu.be/cV5HArLYajE) in particular is great, though not directly relevant to this post
[^3]: [&udm=14](https://arstechnica.com/gadgets/2024/05/google-searchs-udm14-trick-lets-you-kill-ai-search-for-good/) for the win, for as long as it lasts...
