---
title: 'Playing a desktop-only port on mobile: my Android wrapper with help from AI'
createAt: '2026-12-28'
updateAt: '2026-12-28'
author: 'David Alfonso Pereira'
authorPhoto: '/david-portafolio/profile.webp'
authorPhotoAlt: 'David Alfonso'
tags: ['programming', 'android', 'artificial intelligence']
description: 'How I built an Android wrapper for a fan-made web port, the challenges I ran into, and why context was everything when working with AI'
image: '/david-portafolio/blogs/android_wrapper.webp'
---

# Playing a desktop-only port on mobile: my Android wrapper with help from AI

<img src='/david-portafolio/blogs/android_wrapper.webp' alt="Android wrapper for ffta2.dev" class="img-blog" />

I recently came across an incredible project, but when I opened it on my phone I realized it only works on PC.

The project is [ffta2.dev](https://ffta2.dev), a web port of _Final Fantasy Tactics A2_ made by a fan, **floodvalve**. The game runs in the browser and even has multiplayer, but there is no mobile support: open it from a phone and the site greets you with a _"Play on a PC"_.

So I set out to build an [Android wrapper](https://github.com/David200197/ffta2-android-wrapper) made in Kotlin. I want to make one thing clear from the start: **all the credit for the port goes to floodvalve**. My part is just the bridge that lets you play it on mobile.

## What is Final Fantasy Tactics A2, and what is the port?

Before talking about the wrapper, it's worth clarifying the two pieces I'm bringing together, because they are not the same thing.

The original game. Final Fantasy Tactics A2: Grimoire of the Rift is a turn-based tactical RPG from Square Enix, released in 2007 for the Nintendo DS. It is part of the Ivalice Alliance series and the sequel to Final Fantasy Tactics Advance (GBA). The premise: Luso Clemens, an ordinary boy, ends up trapped inside a magical book in the world of Ivalice, and to get back home he has to complete the grimoire. The gameplay is the genre's classic formula: turn-based battles on a grid, with classes, jobs, races (Hume, Moogle, Nu Mou, Viera, Bangaa, Seeq, Gria…) and clan management with missions that unlock as you go. It's a long game, with plenty of customization and a curve that rewards planning more than reacting.

The port. ffta2.dev is a web port made by fan floodvalve that brings the game to the browser. It is not an emulator: it is a reimplementation that runs in the browser and, on top of that, adds something the original never had: multiplayer. The problem is that it is designed for desktop. Open it from a phone and the site answers with a "Play on a PC", and that's where the experience ends. That is exactly what my wrapper set out to solve: not rewriting the game, but making the port behave as if you were on a PC, even though you're on a phone.

In short: the original is a 2007 tactical RPG for the DS; the port is a web version with multiplayer that only works on desktop; and what I built is the bridge to play it on Android without touching floodvalve's work.

## What does the wrapper do?

At its core, the idea is simple: a `WebView` that loads the real site and injects a patch **before** the game boots. Since it is still the original site, login and multiplayer work with no tricks.

On top of that, the app adds:

- **The desktop version on your phone**, scaled to the screen.
- **A floating button** with a quick-access menu (ESC, ALT, TAB, right-click and more) and a virtual gamepad with a D-pad and a numeric keypad.
- **Its own in-game keyboard**, so the Android one doesn't push the screen out of place.
- **Touch gestures** the game never planned for, like dragging characters or pinch-to-zoom.
- **A Booster Mode** that mutes notifications and shows device status.

To use it, you need your own legal ROM of the game: the app doesn't include one.

## It all starts with context

In another post I talked about how [everything in AI runs on context](/david-portafolio/en/blogs/about_context_in_ia). This project was the trial by fire.

The problem was obvious: the game isn't mine. I had no repository, no documentation, and nobody to ask how it worked inside. And if you ask an AI _"why is my game slow on mobile?"_, it will answer with a generic list of tips.

The solution was to **manufacture the context** with scripts:

- **A live snapshot of the game.** The `shot-html` command saves the HTML, CSS and JavaScript of whatever is on screen, and generates a `context.md` ready to hand to the AI.
- **The full front end.** `fetch_front.py` downloads all the site's public files by following their references, so you can study how it is put together.
- **Data instead of gut feelings.** `metrics.js` gets injected into the page and logs FPS, jank, memory and canvas while I play.

With that, the conversation changed completely. It was no longer _"it's slow"_, but _"graphics memory climbs during combat — here are the measurements, and here is the code"_. The first question can only be answered by guessing; the second can be investigated.

## The challenges

### Convincing the game it was on a PC

Tricking the JavaScript wasn't enough. The CSS still knew it was running on a touch screen and applied its own design, so those rules had to be rewritten as well.

### Performance

The game was drawing at the screen's real density: enormous canvases, far more pixels than a pixel-art game needs. Capping that resolution was key, though some canvases slipped past the cap because they got their size another way.

A graphics-memory problem also came up, which forced me to add a fix of my own with an unfriendly name: `READ_FREQUENTLY_2D`. Later the bug was fixed in the original game and I could switch it off (`READ_FREQUENTLY_2D: false`). Deleting or switching off a patch that's no longer needed is part of the job too.

### Fingers aren't a mouse

Dragging a character made the browser interpret the gesture as scrolling and let go of it. The two-finger zoom would cut out after just a few pixels. Things that simply don't exist with a mouse.

### The right-click

My first idea was a two-finger tap. It sounded natural, but in practice it didn't work well. I replaced it with an **RClick** button: you press it, the menu closes, and your next tap is a right-click. Less elegant on paper, much better in the hand.

## The takeaway

AI helped me enormously, but it wasn't magic. **The quality of its answers depended on the quality of what I gave it.** The time I spent writing scripts to extract information wasn't a detour from the project: it was what made it possible.

And a second lesson: just because something compiles, or sounds right, doesn't mean it works. The two-finger gesture looked like a good idea until it was time to actually use it. Testing on a real device always gets the last word.

So the next time an AI gives you a generic answer, before switching models, ask yourself: **what does it know about your problem?** Probably a lot less than you think.
