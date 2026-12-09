# Lusona

Draw a lusona in sand. Then its story plays on the wall.

Lusona is an interactive sand installation about sona, the sand drawings of the Chokwe and Luchazi peoples of eastern Angola, Zambia and DR Congo. A visitor traces a traditional lusona in real sand with one finger, in one unbroken line. When the line closes, the story behind the drawing plays on the wall as a hand-drawn animation.

Devine passion project by Rafaela Henriques, Howest, 2026–2027.

Process blog: https://rafaelahenriques.github.io/lusona-blog/ (repository: `lusona-blog`)

## The story: The path to God

One day, the Sun visited God, who gave it a chicken and asked it to return the next morning. At dawn, the chicken crowed, waking the Sun. God rewarded the Sun with eternal life, allowing it to return every day.

The Moon did the same and was granted the gift of returning every 28 days.

Finally, a human visited God. Tired and hungry from the journey, the human ate the chicken. With no crow to announce the morning, the human woke up too late.

God explained that, unlike the Sun and the Moon, humans would not live forever. But when their time on Earth came to an end, they would return to God.

**Meaning:** life, death, immortality and humanity's connection with the divine.

## Research question

Can drawing a lusona in sand help visitors remember the story it tells?

## How it works

| Part | What it does |
|---|---|
| Sand table | Shallow tray with light, fine sand |
| Projector above the sand | Shows the dots and a guide for how the line runs |
| Depth camera | Sees the finger and its height: at the sand surface it draws, higher up it only hovers |
| Mac with TouchDesigner | Runs the camera input, projection and story playback |
| Drawing check (Python) | Each lusona is stored as a grid of dots; checks whether the traced line follows the path |
| Wall projector | Plays the story when the line closes |
| Sound | Sand and fire ambience, one voice for the story |

## Repository structure

```
touchdesigner/     TouchDesigner project (.toe) and components
python/sona/       Lusona data and the drawing check
story/storyboard/  Storyboard and script for The path to God
story/animation/   Hand-drawn animation: key frames and notes
story/audio/       Voice and ambience
docs/research/     Research notes and sources
docs/playtests/    Playtest plans and results
assets/sona/       Reference drawings of sona
```

Video, audio and animation project files stay out of Git (see `.gitignore`). Keep them in a cloud folder and link to it here.

## Planning

See [PLANNING.md](PLANNING.md). Final deadline: 7 February 2027.

## Sources

- Paulus Gerdes, *Sona Geometry* and the Sona booklet
- Bastin (1961), via Wikimedia Commons: the path to God lusona (CC0)
- Atlas of Endangered Alphabets: sona
