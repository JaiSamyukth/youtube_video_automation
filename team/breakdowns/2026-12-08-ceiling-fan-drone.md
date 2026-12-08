# Virality breakdown: "If you take the ceiling fan down, will it fly? Let's build a drone from zero"

Role: 06 Virality. Date: 2026-12-08. Source: a Tamil vertical video Samyukth shared (brand on the drone: "GMG CREATIONS").

**What this is based on.** 36 stills (one a second for the first 12 seconds, then one every 5 seconds) and the
on-screen Tamil text, translated here. The audio was not heard: there is narration or music all the way through
(mean level -17 dB, no long silences), but what it says is not covered. Run `whisper-local` on the PC for the
voice-over if the spoken hook matters.

## The facts

| | |
|---|---|
| Length / format | 2:11, vertical 720x1280, 30 fps |
| Look | Clean 3D render, one room (fan, rug, scale, side table), camera always moving |
| Title text (0:00) | "Ceiling Fan அ கழட்டி விட்டா பறக்குமா?" = "If you take the ceiling fan down, will it fly?" |
| Disclaimer | "கற்பனை மட்டும்" = "imagination only", top of screen from 0:04 |
| Ending (2:05) | "அடுத்தது என்ன Machine? Comment பண்ணுங்க" = "Which machine next? Comment." then a Subscribe button |

## Beat map

| Time | What we see | Job it does |
|---|---|---|
| 0:00-0:03 | Ceiling fan spinning, air streaks pouring down, question on screen | Hook: a "Can X do Y?" question about something in every home |
| 0:04-0:07 | Fan unscrewed, set on a bathroom scale, spins up, "?" | Curiosity: everyone has a guess |
| 0:08 | Red X | First failure, inside 10 seconds |
| 0:09-0:15 | Arrows: thrust (blue, small) vs weight (red, big). "Thrust < weight". 3.5 kg fan, 350 rpm, scale still reads 2.00 kg | The reason, shown with numbers |
| 0:20-0:30 | Small motor + propeller. Scale 0.31 → 0.25 → 0.00 kg as the gauge climbs 1,800 → 5,300 rpm | Fix #1 works, proven on a gauge. Checklist unlocks "✓ Propeller" |
| 0:35-0:50 | "எதிர் பக்கம் சுத்துது" ("it spins the other way"): the body spins against the blade. "Torque". Two counter-rotating rotors, "↻ + ↺ = 0" | Midpoint turn: it flies but can't stay still |
| 0:55 | Toy helicopter, "Tail rotor" ✓ | Bridges to something the viewer already knows |
| 1:00-1:20 | "? Quadcopter" → four rotors, two each way. Rudder ✗. Motor-speed bars tilt the drone | Escalation: steering without a rudder |
| 1:25-1:35 | "கையால" ("by hand") four sliders: impossible. "? Flight Controller", Gyro, "400/s" | Human limit → the computer takes over |
| 1:40-1:50 | Transmitter, radio waves, Receiver | Control from far away |
| 1:55-2:00 | Long wire ✗ → Battery ✓ | Last problem, last fix |
| 2:05-2:11 | Finished drone close-up, "Which machine next? Comment", Subscribe | Payoff + opens the next episode |

## Why it worked (the four bars from the carousel)

- **Hook (9/10).** A yes/no question about an object every viewer owns. Everyone has an instant guess, and a guess
  is a reason to stay. The answer ("no") comes at 0:08, and that opens a better question: then what would fly?
- **Title (8/10).** The two halves do two jobs: a question for the click ("will it fly?") and a promise of a journey
  ("build a drone from zero"). Plain household words, one English tech word.
- **Storytelling (8/10).** Every part is introduced by a failure first: no lift, then spin, then no steering, then
  too fast for hands, then a wire. Problem → failed try → fix, five times. Nothing is explained before the viewer
  wants it explained.
- **Structure (9/10).** A **parts checklist in the top-left corner** that unlocks one line at a time
  (? Propeller → ✓ Propeller → ? Quadcopter ...). It is a progress bar: the viewer always knows how far they are and
  that the drone isn't finished yet. That one device carries the watch time.

Smaller devices worth copying:
- **Numbers as proof.** The scale and the rpm gauge turn "it lifts" into something you can watch happen (2.00 kg → 0.00 kg).
- **Red X / green tick** on every attempt. Instant read with the sound off.
- **One set, moving camera.** Cheap to make, never static.
- **Familiar bridge.** Ceiling fan → toy helicopter → drone: each step leans on something the viewer already knows.
- **Comment prompt that is a real question** ("which machine next?") feeds the next video's topic and the comment count.

## Against our 7 tests

| Test | Verdict |
|---|---|
| 3 s: why stop scrolling? | Pass. The question is on screen at frame 1 |
| 10 s: what am I curious about? | Pass. "It failed, so what would fly?" |
| New info every 10-15 s | Pass. A new problem roughly every 10-15 s, all the way to 2:00 |
| Midpoint: has something changed? | Pass. Torque at 0:35: it flies but spins itself |
| Escalation | Pass. Each part is harder than the last |
| Payoff worth the time | Pass. A complete drone that makes sense part by part |
| Rewatch: does the ending change the beginning? | Weak. The ending doesn't look back at the ceiling fan. A closing line like "and the ceiling fan? It was a drone missing five parts" would close the loop |

Other weak spots: 2:11 is long for the Shorts feed; the generic "Subscribe" adds nothing.

## How we use it (the method, never their look, set or brand)

**New format: "Build it from zero" (hook formula 13), in our stickman paper style.**
- A hand-drawn parts checklist in the corner that ticks off as the stickman solves each problem.
- Every part enters with a failure first (a red ink X), then the fix (a tick).
- One drawn gauge or scale that proves each fix with a number.
- Our Shorts are 40-55 s, so split a build into a **2-3 part series**: each Short unlocks 2 parts and ends on the
  next problem ("it lifts... and then it starts spinning"). That is the comment hook and the next video in one.
- Close the loop at the end: the last line looks back at the starting object.

**Topics queued** (level-up / technology, and genrec-tech):
- "Can a table fan cool a room? Build an air conditioner from zero" (the fan only moves heat around; you need to move heat *outside*)
- "Two tin cans and a string: build the internet from zero"
- "Can a calculator think? Build a chatbot from zero, starting with one if-statement" (genrec-tech)
