# Planning

From the pitch (8–9 December 2026) to the final deadline on **7 February 2027**.

The pitch feedback is built into the plan. Every point was expected, but each needs more thought:

1. Make the story and the finger tracing clearer for the visitor
2. Think through how everything will work together
3. Clearing the sand for the next visitor
4. Use the depth sensor for more than finger tracing
5. Streamline the step from finger tracing to the story

## Milestones

| # | Milestone | Done by |
|---|---|---|
| M1 | Flow and story decided | 20 Dec |
| M2 | Drawing check works on screen | 3 Jan |
| M3 | Sand table works with camera and projector | 17 Jan |
| M4 | Full prototype: sand to story, first playtest | 24 Jan |
| M5 | Final installation and documentation | 7 Feb |

## Week by week

### Week 1 · 9–13 Dec · After the pitch
- [ ] Fill in the pitch self-evaluation (done)
- [ ] Set up this repository
- [ ] Sketch the full flow, from sitting down to the sand clearing (feedback 2)
- [ ] Choose a depth camera that works with TouchDesigner on Mac

### Week 2 · 14–20 Dec · Flow and story → M1
- [ ] Storyboard the moment from closing the line to the story starting (feedback 5)
- [ ] Decide how the visitor knows what to do: dots, guide line, sound, text? (feedback 1)
- [ ] Write the story script and the voice text for The path to God
- [ ] List what else the depth camera could read: sand height, a hand entering the table, two hands (feedback 4)

### Week 3 · 21–27 Dec · Drawing check (holidays, lighter week)
- [ ] Store the path to God lusona as a grid of dots in `python/sona/`
- [ ] Write the path generator and the segment check
- [ ] Test with the mouse on screen

### Week 4 · 28 Dec–3 Jan · Story animatic → M2
- [ ] Rough animatic of the story (timing, key frames)
- [ ] Drawing check gives a clear result: line closed or not → M2

### Week 5 · 4–10 Jan · Camera and touch
- [ ] Depth camera in TouchDesigner: finger at the surface draws, higher up it hovers
- [ ] Try one extra use of the depth data from week 2 (feedback 4)
- [ ] Start the hand-drawn animation

### Week 6 · 11–17 Jan · Sand table → M3
- [ ] Build the sand table: shallow tray and light, fine sand
- [ ] Projector above the sand: calibrate dots and guide to the tray
- [ ] Test ways to clear and smooth the sand quickly (feedback 3)
- [ ] Borrow the two projectors from Howest

### Week 7 · 18–24 Jan · Sand to story → M4
- [ ] Connect it all: line closes → story plays on the wall projector
- [ ] Add sound: sand and fire ambience, one voice
- [ ] First playtest with people who don't know the project
- [ ] Research question test: ask visitors to retell the story afterwards

### Week 8 · 25–31 Jan · Fix and finish
- [ ] Fix what the playtest showed
- [ ] Finish the hand-drawn animation
- [ ] Second playtest

### Week 9 · 1–7 Feb · Final → M5
- [ ] Polish the transition from drawing to story
- [ ] Write up the research blog and playtest report
- [ ] Record a video of the installation
- [ ] Final delivery: 7 February

## Deliverables

1. Sand table installation with camera and projection
2. The path to God lusona, with its story on the wall
3. Drawing check in TouchDesigner and the hand-drawn story animation
4. Research blog and playtest report
