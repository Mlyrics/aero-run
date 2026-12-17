# AERO RUN

[**Play AERO RUN in your browser**](https://aero-run.mlyrics.chatgpt.site)

Launch the ION-01 off a ramp at the Texas launch site and fly through gaps between vertical stacks of Tesla vehicles. Each gap earns one point. Your browser saves your best score locally.

## First flight

Choose **Cruise** for wider gaps or **Sport** for faster flight and tighter openings. Select **Let's fly** or press **Space** to launch. Use short bursts of thrust to line up with the next opening. Move left to give yourself more time to adjust.

On a touchscreen, tap the play area for a burst of lift or hold to keep the turbines running. Use the on-screen arrows to steer.

| Action | Keyboard |
| --- | --- |
| Launch, lift, or retry after a crash | Space, ↑, or W |
| Steer left or right | ← / → or A / D |
| Descend | ↓ or S |
| Pause or resume | P or Esc |
| Toggle sound | M |
| Toggle fullscreen | F |

## Run locally

Download the [standalone HTML file](https://github.com/Mlyrics/aero-run/raw/refs/heads/main/index.html) and open it in a modern browser. The artwork, styles, and JavaScript are embedded in the file. No build step or package installation is required.

To work on the game with a local server, use Git and Python 3.

```sh
git clone https://github.com/Mlyrics/aero-run.git
cd aero-run
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000). Scores are stored separately for each browser and site.

## Adjust the flight modes

In [index.html](index.html), search for `const options=` to find the starting settings. Change `speed` to adjust how quickly obstacles approach, `gap` to change the opening, or `spacing` to move stacks closer together or farther apart.

| Mode | Speed | Gap | Spacing |
| --- | ---: | ---: | ---: |
| Cruise | 153 | 214 | 308 |
| Sport | 192 | 187 | 305 |
