---
layout: post
title: "Week 1: concept and pitch"
summary: "From the first idea to the pitch: what I read, what I looked at, the feedback I got and what comes next."
---

This week I pitched Lusona: a visitor draws a lusona in sand, and when the line closes, its story plays on the wall. The story I'm starting with is The path to God.

## 1. Resources I consulted

**On sona and the story**
- Paulus Gerdes, the Sona booklet and his work on sona geometry: how sona are drawn, the grid of dots and why about 60% are drawn in one line
- Bastin (1961), via Wikimedia Commons: the path to God lusona and its story
- Atlas of Endangered Alphabets: sona as a storytelling tradition, told around a fire or under trees
- Science News and the AMS Feature Column: the mathematics behind sona
- UNESCO: sona were added to Angola's intangible cultural heritage list in 2023

**Precedents**
- *AR Sandbox* (UC Davis): real sand, a Kinect camera and a projector
- *Terraform Table* (Tellart for the V&A): a sand table with a depth camera and a projection that responds to the sand
- *Sandbox* (Rafael Lozano-Hemmer): a camera detects hands reaching into sandboxes and projects them live

None of them trace a drawn line or tell a story. That is the gap Lusona fills.

## 2. Feedback I received

The teacher liked the concept because it has meaning: the lusona is not just a drawing, it carries a story. All other feedback was expected, but I want to think more about each point:

- Make it clearer for the visitor what to do (the finger tracing) and what the story is
- Think through how everything will work together
- How the sand is cleared for the next visitor
- Use the depth sensor for more than tracing the finger
- Make the step from finger tracing to the story clearer and more streamlined

## 3. Technologies I investigated

| Technology | Why | What I found |
|---|---|---|
| Depth camera | Tell drawing from hovering | It measures the height of the finger, so at the sand surface it draws and higher up it only hovers |
| Projector above the sand | Show the dots and a guide | The hand shadow is not a real problem; losing the fingertip under the hand is, so the camera should sit close to the projector |
| TouchDesigner on Mac | Camera input, projection and playback in one place | Fits the setup; Howest lends the projectors, I bring the rest |
| Python drawing check | Know when the line is correct and closed | Each lusona can be stored as a grid of dots, so the check compares the traced path to that grid |

**Benchmark:** the AR Sandbox proves that a camera and projector over real sand works. It filters hands out, though, while I need the opposite: the hand is the input.

## 4. Difficulties

- **Which depth camera.** It has to work with TouchDesigner on a Mac. I haven't chosen one yet.
- **Two projectors from one Mac.** I need to check how many displays my Mac can drive.
- **Clearing the sand.** The sand has to be smooth again for the next visitor, quickly.
- **From drawing to story.** The moment the line closes and the story starts has to feel like one experience, not two separate parts.

**What changed along the way:** I started with a VR game, then dropped VR for real sand, because touching the sand matters. I also dropped the idea of the drawing rising from the sand onto the wall. For now it's simpler: draw in the sand, then the story plays on the projector, in my own hand-drawn animation.

## 5. Next steps

- Sketch the full flow, from sitting down to the sand clearing
- Storyboard the moment from closing the line to the story starting
- Decide how the visitor knows what to do: dots, a guide line, sound or text
- Choose a depth camera
- Write the story script and the voice text for The path to God

**Research question:** can drawing a lusona in sand help visitors remember the story it tells? I'll test this by asking visitors to retell the story afterwards.

Milestones until the final deadline on 7 February:

| Milestone | Done by |
|---|---|
| Flow and story decided | 20 December |
| Drawing check works on screen | 3 January |
| Sand table works with camera and projector | 17 January |
| Full prototype from sand to story, first playtest | 24 January |
| Final installation and documentation | 7 February |
