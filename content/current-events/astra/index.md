---
title: "GPT-6.3 Astra"
date: 2026-12-18
author: "Evan Economou"
draft: false
description: "OpenAI's newest model's native understanding of video lets it do some invasive things"
---

Last Friday, December 11th, OpenAI released their newest model, GPT-6.3 Astra. A substantial amount of their [announcement](https://openai.com/index/introducing-gpt-6-3-astra) focused on the model's new capabilities in 3D modeling and a brand new ability to natively understand the contents of video and audio. Essentially, they claimed that Astra can pick up on details in video and audio that previous models would have missed.

In the article I wrote about [how AI models work](/education/black-box/), I talked about how AI models use software called tools to process things that they can't inherently understand. In the case of video, that looked like breaking the video down into individual frames, looking at them like images, and processing the audio separately. Astra's "native" workflow looks a lot more like ours, where it can process the entire package at once by understanding things like motion, the flow of time, and the relationship between sound and the contents of a video.

I wanted to talk about some of the viral things people have been discovering Astra can do, and give my insight on why they matter.

### Un-Shredding Documents

Thijs Simonian, a 20-year-old Stanford student, put four documents through a cross-cut shredder. These included a photo of a dog, a mock Social Security card, a W-9 and an invoice. He gave Astra one overhead scan of the pile, and he says it [rebuilt all four in about 20 minutes](https://www.nbcbayarea.com/news/local/stanford-student-reconstructs-shredded-pages-ai/4192894/) without being told how many documents there were.

This was applied in practice to some shredded files released as [part of the Epstein files](https://www.cbsnews.com/news/ai-chatgpt-reconstructs-shredded-epstein-files/), demonstrating this outside of any sort of controlled environment. A CBS reporter had already tried and failed to assemble these files, both by hand and with older AI models. Simonian turned about 109 pages of shreds into 182 reconstructed panels. Most of what came back was mundane, like receipts, Amazon orders and staffing lists, but whoever shredded those pages probably assumed that was a secure way to obscure the information contained on them, which is not necessarily the case anymore.

### Listening To Your Keyboard

A Reddit user [filmed themselves typing with the keyboard out of frame](https://www.reddit.com/r/OpenAI/comments/1yj4jm9/astra_63_can_figure_out_what_i_am_typing_from/) and asked Astra what they had typed. It got several of the words and declined to repeat the one that looked like a password. Astra used both the video and the sound, but according to the user, the audio was far more useful. It did much worse with random letters and numbers, so random passwords may be harder to recover.

This capability isn't necessarily new with Astra, but it used to be a lot more difficult. In a [2023 study](https://arxiv.org/pdf/2308.01074), researchers recorded someone typing on a laptop with a nearby phone and identified the keystrokes with 95% accuracy. They had to train their own model to do it, though, and Astra is available to anyone with a paid ChatGPT account. Consider muting yourself when you type a password on a video call or while recording.

### Reading Your Fingers

Astra can also reportedly work out what you're typing on a phone when the camera can't see the screen. A startup called Intelligence used a MacBook webcam to film passcodes being entered on a phone with its screen hidden. In four out of five videos, [the right code was in Astra's first 10 guesses](https://www.androidauthority.com/viral-gpt-6-3-astra-type-guess-phone-password-3747103/). The codes were random, so 10 blind guesses would only work about [0.1% of the time](https://theoutpost.ai/news-story/viral-demo-says-gpt-6-3-astra-can-guess-your-phone-pin-from-video-no-one-has-checked-35247/).

Five videos is a tiny test, and Intelligence hasn't published the process they used to get Astra to achieve those results. The videos also had sound, so we don't know how much of this came from watching fingers and how much came from hearing the rhythm or associated sounds of taps.

Some of the other password claims look weaker. One viral post showed Astra reading text reflected in someone's eye, but when another person tried it with high-resolution footage and enlarged text, it [didn't recognize a single character](https://www.techtimes.co.uk/tests-challenge-gpt-63-astra-password-eye-reflections-1811161).

### Lip Reading

There have been some claims of Astra being able to read lips, but I am more skeptical of these. There have been a bunch of examples floating around the website formerly known as Twitter, like examples with Trump and Epstein conversing, but none of them explain the methodology or tools available to the model.

[This example](https://econotimes.com/GPT-6-3-Astra-Accuracy-Rises-From-8-2-to-71-7-After-Tool-Access-1787278) by a podcast host named Alex Volkov showed that Astra was only able to get an accuracy of about 8% without access to external tools. However, it was able to get about 72% of words correct when using tools, so the danger is still there but it doesn't seem to yet be a native capability of the model. Realistically, if anyone were to be using this model to try to read lips it would be in conjunction with tools, but it is good to evaluate them separately.

## The Takeaway

If you've read all this and are thinking something along the lines of "I should just never log into my phone or bank account in public again" or "I should just never have a private conversation in public again," those thoughts aren't wrong, but I think they undersell the scale of the issue here. I do still recommend making sure you take the easy steps to protect yourself, like using facial recognition or fingerprint readers when possible, but consider the big picture as well.

The bigger implication here is for one of the main capabilities AI technology is being developed to support: the ability to process and understand data on an obscene scale. Older models could only do this with specific kinds of data, like text or numbers, but Astra opens the door to a whole new world of video analysis.

In our current world we are almost constantly captured by some sort of video feed. Whether it is the video we put up willingly on social media, being caught in the background of someone filming on public transit, CCTV, Meta Glasses, or video doorbells, video is one of the biggest wells of data that exists anywhere. Astra has started to reveal the possibility of anyone with access to that footage having the power to analyze it at a level of detail and a scale that weren't possible before. Similar to how we can create digital footprints for people for the purposes of things like targeted advertising, the mass automated analysis of video would allow a physical footprint to be created to measure your path through the world.

### Astra is the worst frontier model we will ever see

Whenever news like this breaks about a new capability in a new model, it is important to remember that this model hasn't been around long enough for any of these results to be rigorously verified, but they do seem to indicate a pattern. 

It is also very important to remember that the model we are talking about is **just** the latest publicly available model. We are still actively barreling forward with development of these models, and we as the public have no idea what capabilities are coming down the pipeline next.

![Chart from Anthropic plotting capability scores (Anthropic ECI) for Anthropic and OpenAI models from 2023 to late 2026. Both companies' top released models climb steadily from around 120 to around 175–180, roughly neck and neck, with GPT-6.2 Astra as OpenAI's most recent point. Anthropic's unreleased internal models sit above every released model at the top right, the highest near 186.](anthropic-and-openai-anthropic-eci-over-time.png "Anthropic's unreleased internal models score above every publicly released model. Source: [Anthropic](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)")

This graph comes from Anthropic, and plots how capable their models are. The key thing here is how much more capable the unreleased internal models are than the publicly available ones, and how those capabilities seem to be accelerating. If we have public access to a model that can read lips with the right tools, know what you're typing on a phone, and recreate a shredded document, it is hard to imagine what a private model that the government or one of the frontier companies has access to could do.

### The Retrofitting of Capability

Something that has come up a lot in recent discussions about our current outdated encryption standards is that anything collected right now will be permanently susceptible to the types of attacks that it is currently vulnerable to. If an attacker grabbed encrypted data right now, they may not be able to decrypt it currently, but in the future when we have the capability to break that encryption that data becomes exposed, no matter how much we update current systems.

I think we will see a similar issue arising with video data, where companies that have been hoarding all of this information in the form of video for decades will finally have the capability to do something new with it. Even if all these abilities are proven false and Astra's abilities aren't as impressive as they seem right now, a future model in the next few months or years will very likely be able to gain insights from video that we don't think are possible right now, and that will be able to be applied to any video that's been saved. Once these capabilities arrive, it will be too late for us to change our habits or what video we allow to be put out there, and we should start considering preemptive changes now that the writing is on the wall.

Overall, this just represents the trend that we are constantly seeing it get cheaper, easier, and less obvious than ever before to run a surveillance state or even for an individual to gather unreasonable amounts of information about someone else. If reading this article made you want to do something about it, I summarized some information about [how to contact your politicians](/current-events/contacting-senators/) in a previous article.