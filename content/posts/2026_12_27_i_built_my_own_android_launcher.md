+++
title = "I Built My Own Android Launcher for Free. What Does That Mean for Developers?"
date = "2026-12-27"
author = "Vasya Drobushkov"
authorTwitter = "krossovochkin" # do not include @
cover = ""
tags = ["development", "android", "ai"]
keywords = ["development", "android", "launcher", "ai"]
description = ""
showFullContent = false
+++

This story started with an Android launcher. I had been using the same one for over a decade, having unlocked all its features back in the day with a one-time, lifetime payment.

My setup is pretty basic: two home screen pages, two widgets, a number of my most used apps, a dock with the most important ones, and an app list organized into folders, with a top row for the apps I use most.

The best thing about a custom launcher is that it is device-agnostic. Whether I had a Pixel, a Samsung, a Nokia or, as now, a Motorola, I stayed productive because the look and feel were always the same.

## When the launcher changed

For years there wasn’t much development, mostly support for new Android versions. That was totally fine: I had paid long ago and didn’t expect much.

Recently something changed. A lot of new AI features appeared, with an additional payment system, no clear benefit and a bigger app as a downside. I started researching and found out that the original developer had sold the app long ago and is no longer even part of the team behind it. There are also privacy concerns about what data it collects and where that data goes.

I got suspicious and started looking for alternatives. It turned out to be surprisingly hard to find anything comparable. The only launcher with somewhat similar features required a one-time payment or a subscription for basics such as folders. It reminded me of a to-do app that wanted money to enable notifications.

I find this kind of thing embarrassing. Native launchers lacking folders is no reason to charge me for them. It is basic functionality. Still, everyone can set any price they want, and I can simply not pay.

## Building my own

So that is what I did. But my old launcher’s new AI features, meant to set it up intelligently, gave me an idea: what if I used AI to build my own launcher, just for myself?

And I did. It took two days in the free Claude chat with Sonnet 5.6 (medium), only because of usage limits. Claude’s actual working time was probably about 10 minutes.

1. I wrote an initial prompt with 15 very high-level points describing the features I wanted: home screen pages, widget support, notification badges and so on.
2. I asked for a zipped project and instructions for creating a GitHub repository from Termux.
3. On GitHub, I got a workflow that built an APK I could download.

The first result was insane. It was a working launcher. It wasn’t perfect, but everything was functionally in place, even deep links for making it the default launcher and granting notification access for badges.

Then I exported the setup from my old launcher, asked Claude to add an import for that format, and boom: everything looked pretty much like before. After two more rounds of animation improvements and minor tweaks, it now looks about 80% like my old setup.

So, instead of paying for an app without knowing what is inside, I have a personal launcher built by AI that:

- is easier to maintain, because I can focus on my own use cases, my own device and a single screen size
- cost me nothing
- I built from my phone, while on the go
- I can trust with my privacy, because I see the exact code and nobody can sneak anything into it

## Mixed feelings

And yet I have mixed feelings, because I am a developer myself. People work, try to create something good and expect to be paid for their time and resources, only to find that anyone can build what they need in 10 minutes for free. Sure, I am experienced in app development, so maybe not everyone could do exactly the same.

I thought about it for a long time, and here are my takeaways.

Even before AI, I believed that a service in itself has no value, because at a high level it is easy to understand what it should look like. Imagine a marketplace. You could build the best website and backend, but you still need customers and suppliers: those who provide value and those who pay for it. The service just sits in between and produces no value of its own. People can sell goods offline, too. A service can drive growth or cut costs, but that is not the same as being the value.

Or take a weather app. You can make the best one in the world, but without data it is useless. If you simply call a third-party API, the value is in the data it serves, or perhaps in some complex algorithm behind it, not in your app.

A launcher is the same. It doesn’t really have any data: the icon layout is built by the user, not by an algorithm. Things like grid placement and drag and drop are either common or, again, driven by the user. A launcher is just a service, a tool, so in the age of AI it doesn’t have much value.

AI just made this visible. Developing a service used to take a lot of time and money. Now it can be very cheap. Building a launcher on my own would have taken me weeks, because I would have had to learn a lot. And I don’t want to learn that: it doesn’t help my growth, my work or anything else. I don’t want to be an expert in Android launchers. I want to solve specific problems.

I have other apps that lack functionality I need. I could ask their support for it, but it likely won’t be added if I’m the only one who wants it. So I can probably build it myself with the help of AI. I built the launcher on a free tier with a non-frontier model. If I want to make things great, I can spend some money on that too, get apps that work well for me and stop depending on companies that profit from selling my data to advertisers.

## The main idea: value is what survives

What does this mean for companies and developers? Profit is where the value is. If your service doesn’t provide direct value, it can be abandoned. If it is just a wrapper or a client app, it risks being demolished by AI.

Writing code is fast. Wiring things together is cheap. So we should concentrate on what brings value:

- data
- algorithms
- real-world goods

A developer can survive only by providing algorithms for specific use cases, including algorithms that collect data. Developers can’t influence the physical world. They can’t fix your bathtub.

Any service that was merely a proxy is almost dead. Services that try to bring AI inside can die too, if people figure out they can use AI to build what they need outside of them.

Value comes from things that are difficult to do, and developing a service or an app was never one of them. The hard part was always understanding what problems people have and how to solve them. That is what we should look into.

What an era to live in.
