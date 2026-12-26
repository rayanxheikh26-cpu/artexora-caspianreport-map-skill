# CaspianReport-Style Map Animations with Claude

Sample prompts and documentation for the **Map Animations System**, a Claude skill by [Artexora Solutions](https://artexorasolutions.com/) that turns a script into a 3D map animation (MP4).

[![Red Sea trade route, black style](https://artexorasolutions.com/map-animations/media/poster-black.webp)](https://artexorasolutions.com/map-animations/)

**[Watch the demos and get the skill](https://artexorasolutions.com/map-animations/)** · [YouTube tutorials](https://www.youtube.com/@Artexora)

> This repository holds documentation and prompts only. The skill is a paid product ($40, one-time) and its files are not included here.

## What it does

You give Claude a script. The skill teaches Claude to plan the shots, check the facts, build a tilted 3D map and render the video with code. After Effects and GEOlayers are not needed.

| It can show | Examples |
|---|---|
| Countries and borders | Highlighted countries, disputed areas, flags, city labels |
| Military scenes | Fleets, aircraft, missiles, bases, range circles in kilometres |
| Trade and transport | Sea lanes, roads, chokepoints |
| History | Old empires with approximate borders |
| Biography | A life journey from city to city |

## Requirements

- A Claude account with code execution and network access turned on
- Your script, in plain words
- Photos of any real people you want on the map

## Quick start

1. Get the ZIP file from the [product page](https://artexorasolutions.com/map-animations/).
2. In Claude, open **Plugins**, choose **Add**, then **Upload plugin**, and select the ZIP. In older versions of the app, use **Customize**, then **Skills**.
3. In **Settings**, under **Capabilities**, turn on code execution and network access.
4. Start a chat with one of the prompts below.

The first run downloads free map data (about 600 MB), so it takes longer than later runs.

## Styles

| Style | Look | Good for |
|---|---|---|
| `black` | Dark land, blue water, white borders | War and security |
| `white` | Pale land, main country in natural relief | Explainers, biographies |
| `pink` | Soft land, each side in a flat colour | Two-sided conflicts, empires |

## Sample prompts

### Trade route

```text
Use the war-map-animation skill. Style: black.
Make a map animation from this script:

Ships leave the Suez Canal and sail down the Red Sea.
At the Bab-el-Mandeb strait, the route narrows.
Any attack here forces ships to sail around Africa.
```

### Fictional conflict

```text
Use the war-map-animation skill. Style: pink.
This is a fictional scenario. Label it "Fictional scenario" on screen.

The year is 2041. An Italian fleet leaves Taranto and sails toward Corfu.
Greece fires missiles from Patras and stops the fleet halfway.
After ten days, both sides agree to a ceasefire.
```

### Old empires

```text
Use the war-map-animation skill. Style: pink.
Show the Roman and Parthian empires around 200 AD.
Name both empires, mark Rome and Ctesiphon,
and end on the border between them.
```

### Life journey

```text
Use the war-map-animation skill. Style: white.
A man is born in Lahore in 1950, studies in Karachi in 1972
and moves to Islamabad in 1998. Show the journey and the years.
I will attach his photos.
```

### Asking for changes

```text
Before the full render, show me one still frame per shot.
Move the flag so it doesn't cover the capital.
Start the second shot closer to the strait.
```

## Writing scripts that map well

- Name real places. The map can't draw "tensions rose in the region".
- Put one idea in each sentence, so each sentence can be one shot.
- Give exact years, distances and base names, then check them.
- If you have a voice-over, attach it so the shots follow its timing.

## FAQ

**How long does rendering take?** About seven seconds of work for each second of video on a two-core machine.

**Are the borders accurate?** Modern borders come from [Natural Earth](https://www.naturalearthdata.com/). Historical borders are approximate. Review every video before you publish it.

**Can I use the videos commercially?** Yes, for your own videos and paid client work. The skill itself may not be resold or shared.

## Support

Email [support@artexorasolutions.com](mailto:support@artexorasolutions.com).

## Disclaimer

Made by [Artexora Solutions](https://artexorasolutions.com/). Not affiliated with or endorsed by CaspianReport or Anthropic. Claude is a product of Anthropic.
