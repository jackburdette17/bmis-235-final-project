# F1 26 Setup Finder

**BMIS 235 Final Project** | Jack Burdette | Gonzaga University | Professor Correia

**Live site:** (paste your GitHub Pages or Cloudflare Pages link here)

## The problem

**The problem:** The problem I’m focusing on is that for the Formula 1 video games, it’s hard to know the optimal race strategy and car setup for the variety of conditions. My site is going to provide the optimal car setup for each condition, as well as what tire strategy they should employ. The problem was something that I and a lot of other players of the game have struggled with, which is that most of the setups posted by the community are made by pro players with a major skill gap to normal players.

**How I found it:** I found this problem because I have close to 6000 hours across 5 of the F1 games. I’ve always found it hard to find the perfect setup for the car based on my driving style, especially when the race is in mixed weather conditions.

**What “fixed” looks like:** I know the setup is working once you compare the feeling of the setup provided in game with the custom setup here.

## The solution

A website where a player picks their conditions and gets a full car setup and a tyre strategy.

**You choose:**
- Cars: 2025 game cars or 2026 DLC cars
- Input: steering wheel or controller
- Weather: dry, wet, or mixed (starting dry then turning wet, or starting wet then drying)
- Track: 24 circuits
- Car balance: balanced, oversteery or understeery

**You get:**
- A full setup laid out like the in-game screen: aerodynamics, transmission, suspension geometry, suspension, brakes and tyre pressures
- Short tuning notes explaining the setup and how to fix it if it still feels wrong
- A tyre strategy for short (25%), medium (35%), half (50%) and full race distances, with the compounds, laps per stint, the optimal pit lap and the pit window for each stop

## How it works

- **Setups:** each setup starts from one baseline and is adjusted for the track (downforce need, bumpiness, traction), weather, input device, car balance and car era. For mixed weather the setup is a compromise that leans slightly toward the wet.
- **Cars:** the 2026 cars are treated as lighter and smaller with less downforce and drag, so they get more wing, softer springs and bars, and slightly lower ride height, brake pressure and tyre pressures than the 2025 cars.
- **Tyre strategy:** each track has a race length and a tyre wear rating. Tyre life depends on the compound, the track, the car balance, the car era and the race length (tyres wear faster per lap in shorter races, but not in direct proportion). Every race has at least one stop, and dry races use two different compounds. In mixed weather, the weather-change stop is estimated at about half distance.

## Testing and limits

- I tested the setups on controller, including mixed conditions. I plan to test with my racing wheel over winter break.
- I judged the setups by feel in the game, comparing them with the in-game setups. They are generated from rules, the slider ranges were read from game screenshots, and a few are assumptions.
- The 2026 car adjustments, tyre life numbers, track wear ratings and race lap counts are estimates and may not match the game exactly.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Home page: the problem, the setup finder, and the “Did it work?” section |
| `presentation.html` | Landing slide for the two-minute presentation |
| `takeaways.html` | Takeaways slide |
| `README.md` | This file |

Everything is plain HTML, CSS and JavaScript in the page files. There is no build step and no other files to install.

## Run or deploy

Open `index.html` in a browser to run it locally. To publish, push the files to the top level of a public GitHub repo and turn on GitHub Pages, or connect the repo to Cloudflare Pages with no build command.

## Tools and AI use

I built this site with help from Claude (Anthropic), which wrote most of the code. I wrote the problem statement, how I found it, what “fixed” looks like, the “Did it work?” answers and the takeaways myself.
