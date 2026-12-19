+++
title = "Lazy Engineers in the Age of AI"
date = "2026-12-19"
author = "Vasya Drobushkov"
authorTwitter = "krossovochkin" # do not include @
cover = ""
tags = ["development", "engineering", "ai"]
keywords = ["development", "engineering", "ai"]
description = ""
showFullContent = false
+++

This year was crazy in terms of AI. It is so exciting but at the same time a little bit worrying how things are progressing.  
I remember when I just started to use ChatGPT, quite late I would say. It was a very weird experience and I had to come up with use cases for it. Starting with something classic like telling a joke, then asking chat instead of searching for a wiki article to check who was the world champion in some particular year.  
Now AI chat is a primary tool for getting answers/overviews on anything - quick checks on car issues, scanning through docs, writing paperwork and more.  
AI is a real assistant today. Interesting that Google Assistant was not that helpful back then.  
And right now it is hard to imagine how I would be able to deal with a wide variety of tasks without it.

Though the changes are more significant at work. I remember when I had barely started to use Copilot as a smart autocomplete. One of my friends from web development told me that Cursor is cool and writes code by itself with very good quality, and I was very skeptical about that.  
At one of the hackathons at work I tried Cursor to make a cool feature that involved rendering a 3D GLB model - I had zero knowledge of anything related to that, but knowing what I wanted to do was enough for a successful demo. I was genuinely impressed, but wasn't able to incorporate it into my daily work as Cursor was not great for Android development.

Then Claude appeared and changed absolutely everything. Working with a terminal was such an easy but powerful idea. You don't need an IDE or a specific application. An LLM is text-in, text-out, so why not use a Unix console, which is good at exactly this?  
(Right now there is an uptick in app usage as well - Claude Desktop, Codex - did I already say that things change fast?)  
Usage of Claude Code changed over time and it is so impressive how fast things are developing.  
From direct interactions with an agent, with manual approvals, to a wide variety of ways to work. It is also impressive how some things appeared and were retired within a few months, like spec-driven development. Now we have skills, auto mode, various MCP connectors, so with a proper setup it is really possible to just give a link to a Jira ticket and receive a working, well-tested and well-documented PR.

So what does it all mean for me?  
I consider myself an engineer. And I am lazy. I think all engineers are lazy.  
One of the things we always fight against is doing the same thing manually over and over.  
You need to create a build and upload it somewhere - it is probably just 5 minutes of your time, but I am lazy, I don't want to manually trigger a release, pick up the file and upload it somewhere.  
I want things to work automatically. I want a build to be created every day, all the checks verified, and the build uploaded on cron without my involvement. Sure, I might spend a week setting everything up. But I know that it pays off: if we want to add more features to that, like file renaming, it will be very easy. Also, it doesn't depend on me - I can go on vacation (or be fired lol) and everything will continue to work.  
But this was never a reason to feel useless, or a reason not to do it - even if it means automating myself. What if I do everything possible and there won't be any work left? I won't be needed?  
Though over time I found that there is always something that can be done or improved. One should just continue to look for it.

This was just an example, but I feel laziness is what makes us better, because instead of spending time on low-level work we can concentrate on something that matters.

We don't want to manage registers ourselves - so instead of assembly we can use C++  
We don't want to manage memory ourselves - so we have garbage collectors  
We don't want to reinvent the wheel for every project - so we create libraries with common functionality to reuse  
We don't want to create UI for each screen separately - so we make a design system with building blocks  
We don't want to think about many different details, so we create high-level endpoints that serve the data we need

Every change like that exposes an API at a higher level of abstraction.  
When you want to buy an apple you don't need to know its chemical formula, how molecules work, or even how it grows on a tree.

And it was always like that at work.  
There was always a business need, and it was always vague and very high-level.  
Later it was discussed, refined and decomposed into lower-level details.  
And for each project it was different because it depended on the requirements and org structure.  
But what is common is that the feature has to be implemented. The code has to be written.

And this is what AI agents now make very simple. Writing code is now much faster than before.  
But you know what - I am a lazy engineer. So typing on a keyboard to get code written is definitely something I would love to avoid.  
For the past three years at least I haven't looked at the details of code implementation much. I always looked at the API, interfaces, how things can be extended later, whether it matches the direction we would like to go in. And I had a chance to delegate the actual writing of the code to my teammates.  
The ecosystem should make things work without having to look closely at the code. We should have tests, tests should pass, tests should describe the feature from a business perspective. Performance? One should have benchmarks etc. If you have things set up correctly then you really stop worrying about the code.  
Did I have no work because I wasn't writing much code? Oh my, I had a lot of things to review, validate and basically decide. And it was exactly engineering work. It was close collaboration with other engineers as well as people from non-engineering - so communication and soft skills were and are very important. And so is system design - it matters more than pure coding skills.

The main question that I'm asking myself - what has always been the bottleneck in development?  
Was it writing code?  
And over my entire career code was never a bottleneck.

Ensuring good quality was a major challenge.  
Understanding what we should do and why was a challenge.  
By the time I write code, all the things are already settled, so it is only an execution phase. Not much is happening there.

So it always felt like time that I, as a lazy person, would like to avoid.  
And now I can do that with AI.

So, I am even lazier now.  
But I have even more work.  
And this is the only thing I would be careful about.

Previously one could "rest" while writing code; now things are very intense.  
It is not uncommon to work on many things at once.  
Context switching was a problem previously, now it is even more of a problem.  
It is so tempting to use AI to the max and do 10 tickets in parallel, though constant context switching and the need to focus can lead to burnout and mistakes slipping through.  
Plan your work to have proper rest. Figure out what pace to keep so that you do not lose track.

Another area where AI changed things for me is personal projects.  
I had a few pet projects and a lot of ideas I wanted to make but had no time for.  
With AI I got a tremendous amount of work done on all of these.  
I was able to migrate one Android project from Views to Compose, bring everything to a modern state, set up instrumentation tests, and reach good test coverage - now I can update dependencies safely. Everything is verified on CI. And it is all done from a phone.  
In another KMP lib I did the same and AI found a lot of tricky bugs.  
I would not have had time for that without AI for sure.  
Especially the Compose migration. I didn't want to rewrite the app, it was architected in a way that allowed gradual migration, but I just knew how much work it is, and I'm lazy. With AI I was able to keep my project alive.

But what is more important is prototyping.  
I had ideas for a trading card game (TCG), roguelike and checkers-like games and around 15 other smaller ideas for libs, games, apps.  
I wouldn't have found time to sit and create a prototype for each of these, not to mention any iterations.  
Guess what? With AI I was able to prototype and iterate on each of these very quickly, to learn in the end that each idea was bad.  
"Unique" game mechanics were just boring, some ideas had very bad balance that was almost impossible to fix, and so on.  
None of my ideas were actually good.  
And here I'm very thankful to AI - I could have been dreaming about doing something like that and telling myself that I just don't have time.  
Now I know the truth - which is a great experience.  
One can't build something meaningful on the first try. Everyone should have a collection of failures to know how to deal with them and use that experience in future projects.

Looking at all this, I don't know where things will go given the speed of change.  
What I can say is that AI is here to stay.  
And we should adapt to that.  
Writing code is no longer a problem and probably some other higher-level activities will be handled by AI next.  
Do I worry about getting fired? Sure.  
But I try to be optimistic. It was never an easy ride and we had to learn new things constantly.

If I could give just one suggestion, it would be to always try to look at levels higher than the one you operate on, and to communicate with people more to understand their needs.  
Then there will be a higher chance to be useful.  
System design and the big picture matter more than any single hard skill. T-shaped people have always been important, and right now AI can close the gap in hard skills and give you more opportunities.  
And be lazy, find what work you can skip and what higher-level work can be unlocked for you with that.

And be an engineer, not just a coder or programmer.

Happy engineering!
