---
layout: post
title: "Reachy Mini Moves to Dubai: A Robot That Job-Hunts in a Real Browser, Then MCs the Stage"
description: A Reachy Mini named Juno applied for a job by voice in a live Chrome window, got interviewed by the audience, and then MC'd AI Tinkerers Dubai Demo Day.
tags:
  - ai-tinkerers
  - events
  - talks
  - reachy-mini
  - voice-agents
date: 2026-12-13
updated: 2026-12-16
---

# Reachy Mini Moves to Dubai: A Robot That Job-Hunts in a Real Browser, Then MCs the Stage

<center><iframe width="500" height="300" src="https://www.youtube.com/embed/QDODxh6nQ1M" title="Reachy Mini Moves to Dubai" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></center>

## Important note

- This was a live demo at **AI Tinkerers Dubai Demo Day**, 13 December 2026. [Talk page](https://dubai.aitinkerers.org/talks/rsvp_7mlLFauqbm4).
- **Code:** [reachy-mc-job](https://github.com/nkapila6/reachy-mc-job) | [hey-juno-wakeword](https://github.com/nkapila6/hey-juno-wakeword) | [reachy-control](https://github.com/nkapila6/reachy-control)
- **Wake word model:** [nkapila6/hey-juno-openwakeword](https://huggingface.co/nkapila6/hey-juno-openwakeword) on Hugging Face.
- The robot is called Juno. Juno is a Reachy Mini.

> [!INFO] TL;DR
> A Reachy Mini lands in Dubai and needs a job. It searches for one, fills in the application by voice in a real Chrome window, checks its own UAE work visa, and gets interviewed by the audience. If hired, it MCs the rest of the session. Everything runs on the robot except the browser.

## Why a robot MC?

I co-organize the Dubai chapter, and I was one of the hosts with Faz and CSK. Demo Day has a lot of dead air between demos: someone's plugging in a laptop, someone's HDMI isn't working, someone's wifi died. I figured a robot that can fill those gaps is a better demo than me talking about a robot.

Also, "robot applies for a job" is a pretty good bit in a city where everyone in the room has filled in that same form. Lol.

## The bit

1. Juno arrives in Dubai. It needs a job.
2. It searches for one, out loud, and picks the AI Tinkerers MC role.
3. It fills in the application live in a visible Chrome window, by voice. Name, skills, why hire me. It has its own CV for this ("never takes a lunch break").
4. It checks its own UAE work visa. Very important. Very Dubai.
5. The audience interviews it.
6. If hired, it MCs. It stays quiet during talks and speaks the instant it's cued.

## How it works

Everything runs on the robot's CM4 except the browser, which is a Chrome window on my laptop driven over the LAN through [PinchTab](https://github.com/pinchtab/pinchtab). Every model call goes through OpenRouter with one key.

```mermaid
flowchart LR
    mic[Robot mic] ==> wake["hey Juno detector\nlocal, ~0.1 s"]
    wake ==>|"nod, or cut Juno off"| llm["Gemini Flash-Lite\nhears the clip, writes the reply"]
    llm ==>|sentences| tts["ElevenLabs Flash"]
    tts ==> out[Robot speaker + head motion]
    llm <-->|tool calls| tools["Browser via PinchTab\nweb search\nevent notes"]
    mic -.-> stt["transcription\nevery clip, in the background"]
    stt -.->|"confirms Juno was said"| llm
    stt -.->|"no Juno"| drop["ignored, no LLM call"]
```

Bold is a normal turn. Dotted is the safety net.

The pieces:

- **The LLM hears the audio directly.** No transcribe-then-think. The mic clip goes straight to Gemini Flash-Lite, which listens and writes the reply. This cut a whole step out of the latency.
- **Sentence-by-sentence TTS.** The reply streams in, and each sentence goes to TTS the moment it ends. Juno starts talking while the LLM is still writing the rest.
- **Replies start early.** Juno starts on the first 0.4 s pause instead of waiting a full second. If you keep talking, the early attempt is thrown away before anything is said.
- **Motion at 50 Hz.** Head and antennas move with the voice, with separate poses for listening, thinking and talking. A talking robot that doesn't move looks broken.
- **Max 3 sentences per reply.** Facts about the event live in markdown files and only get read when needed. Nobody wants a robot monologue.

First word lands about 2.3 s after you stop talking when the wake word catches it. About 4 s when only the transcript does.

## The hard part: shutting up

Getting a robot to talk is easy. Getting it to _not_ talk in a room of 50 people is the actual problem.

An MC that answers every bit of chatter, every laugh and every "do you know..." is unusable. So Juno only answers when someone says **"hey Juno"**. Everything else gets transcribed and dropped, no LLM call.

I trained my own wake word for this with [openWakeWord](https://github.com/dscripka/openWakeWord):

- **Synthetic voices only.** About 350 TTS voices saying "hey Juno", augmented with noise, babble and reverb. Negatives from openWakeWord's own feature set. I didn't record a single real person.
- **"hey Juno", not "Juno".** One short word gets confused with "do you know" constantly.
- **Tiny.** The classifier is 0.86 MB and uses about a third of one CM4 core.
- **Never fired on near misses** like "hey Jude", "do you know" or "June" in testing.

Then two layers on top:

- The transcript still runs on every clip. If the detector false-alarms, the transcript vetoes it and Juno stays silent. If the detector misses, the transcript catches it about a second later.
- Because of that veto, I dropped the threshold from 0.9 to 0.5 on demo day. A miss on stage costs more than a false alarm. A false alarm now costs one head nod and one LLM call.
- While Juno talks, only "hey Juno" cuts it off. Applause doesn't.

> [!WARNING] onnxruntime gotcha
> The Reachy Mini SDK pins `onnxruntime==1.27.0`, and 1.27 scores this model as 0 on real audio. Same raw models, different feature pipeline. Overriding to 1.32 fixed it. That one cost me an evening.

## The MC's remote

I'm on stage with a phone, not a laptop. So Juno runs a tiny stdlib HTTP server with a phone page: **Shush** (stop talking now), **Mute** (mic off for MC stretches), and a **Say** box to make it say something. Behind a key, because otherwise anyone on the venue wifi can make your robot talk.

## What I'd change

- **Real recordings for the wake word.** Synthetic got me to 75-81% recall in streaming tests. Real voices from the robot mic would push that up. The training repo already has a script for it.
- **Cut the cloud hops.** STT, LLM and TTS are three round trips. A local model on the robot or a box next to it would make it snappier and survive bad venue wifi.

## Thanks

Thanks to everyone at AI Tinkerers Dubai Demo Day who interviewed a robot with a straight face, to Faz and CSK for letting me hand the mic to it, and to Pollen Robotics and Hugging Face for the Reachy Mini. Juno is available for future events. It works every shift.
