---
layout: post
title: "Minute 51 is a fact about one download"
date: 2026-12-24 08:00:00
categories: blog featured
permalink: /blog/feed-nec-quest
description: "feed.nec.quest lists every stretch of NEC talk in Dutch football podcasts, with the episode and the minute it starts. How it finds them, and why the minute turned out to be the hard part."
image: /assets/images/feed_nec_quest/og.jpg
image_width: 1200
image_height: 630
---

Dutch football podcasts mostly talk about Ajax, Feyenoord and PSV. NEC gets a few minutes, somewhere in an hour, in some of the episodes. [feed.nec.quest](https://feed.nec.quest) is a page that tells you which episode and which minute.

![The timeline on feed.nec.quest: days on a line, with a card per podcast episode showing the start time and a summary of the NEC talk]({{ "/assets/images/feed_nec_quest/timeline.webp" | relative_url }}){: width="1190" height="900"}

Each card is one stretch of NEC talk: the podcast, the episode, a sentence about what is said, how long it lasts and the time it starts. The button goes to the episode, at the people who made it. The site plays nothing itself. It's fan-made and not official, the same as [the quiz]({{ "/blog/nec-quest" | relative_url }}) was.

## Two minutes in an hour

I started with four podcasts. Together they put out about ten hours of audio a week. When I ran everything they had published since 1 November, that was 84 episodes and 48 hours of audio, and in it 31 stretches about NEC. A typical one lasts about two minutes.

So the pipeline is called eigen-helft, "own half". It's the part of the pitch I care about.

## How it finds them

A Rust program reads the RSS feeds and downloads the new episodes. whisper.cpp transcribes them on the GPU of my laptop, where ten minutes of audio take about 18 seconds. Then Claude Haiku reads the transcript, in two passes.

In the first pass the transcript is cut into windows of about 30 seconds. For each window the model gets those lines plus three minutes on either side, and answers one question: is this part of a conversation about NEC, does it only name NEC in passing, or neither? The three minutes are there because NEC talk rarely starts with the word NEC. In the first episode I measured, the players were named from 49:00 and the club at 51:47.

In the second pass every candidate goes back to the model, with some room around it and no window edges in sight. It returns the first and the last line of the conversation and a one-sentence summary. When unsure it has to pick the earlier start and the later end: a few seconds too many is cheap, a missed opening isn't.

All of that costs about six cents per hour of audio. The transcript stays in the pipeline. The site gets the times, the summary and a number for how sure the model was, and by default shows only what it is sure about.

## The opponent counts

The first prompt found five of the six NEC conversations in the episodes I had labelled by hand, and of the minutes in them only 60%. It kept cutting the conversation the moment the hosts moved to the other team. Which, in a discussion of NEC against anyone, they do all the time.

So there is a rule now: the opponent's side of NEC's match stays in, as long as there is NEC talk on both sides of it. That got it to six of six, and 98% of the minutes.

The hand-labelled episodes are the referee for every change since. In one episode a 16-second preview of the opponent scored higher than the real NEC conversation a few minutes later, which would have put the wrong card on the site and hidden the right one. The model's answers are recorded, so trying a fix means replaying them. That costs nothing, and the score says straight away whether something else broke.

## Minute 51

The first episode that went through gave one stretch of about 80 seconds, starting around minute 51, with both edges within a few seconds of what I heard. Then I downloaded the same episode again. One copy was 3600.3 seconds long and the other 3647.2. The feed said 3572.

The host inserts ads per download, in three slots: before, in the middle and after. The talk itself is identical between copies, it just sits somewhere else. Minute 51 is not a fact about an episode. It's a fact about one download.

That's why a card says "begint rond 15:36", starts around, and why the link opens the episode and not the minute. You scroll the last bit yourself. I'd like the time to be the link, and the site is built so it becomes one as soon as a podcast gives me a link that can start at a time. Today none of them do.

## Active, and every job dropped

The pipeline runs on the Synology NAS at home, which also serves the site. Transcribing wants a GPU, so the laptop takes those jobs from the NAS over HTTP whenever it's on.

For three days the admin page said the laptop was Active while it dropped every job it claimed. Eighteen of them, and nothing newer than 14 December reached the timeline. The work folder in the container belonged to root and the runner didn't, so its first `mkdir` failed. The heartbeat only said "I'm alive", which was true.

Now the runner writes a test file before it looks at the queue, and when that fails the page says "Cannot work". A heartbeat should say that you can work, not that you're running.

## Two days

The first issue was written on 11 December at 23:44. The site was public on 13 December at 23:21. I didn't type much of it: Claude agents wrote the code, one pull request per issue, and a separate one reviewed each of them. My part was deciding things, and listening to whether the minute was right.

## What's next

The winter transfer window opens on 4 January, so the shows that live for it are in now. Ten podcasts are followed, and eight of them have said something about NEC so far.

[feed.nec.quest](https://feed.nec.quest). It's in Dutch, like the podcasts.
