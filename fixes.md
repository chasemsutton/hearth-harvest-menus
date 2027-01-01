# Hearth & Harvest: suggestions (build 50)

## 1. Fix first: the frame limiter is cooking phones

**What's wrong:** between frames, the game spins in place checking the clock instead of resting. The main thread stays about 100% busy even when nothing on the farm moves.

Measured on a PC in a phone-sized Chrome window, on a real 1-acre farm, at 30 fps in every case:

| | Now | Without the spinning |
|---|---|---|
| Sitting still | 99.9% busy | 22% busy |
| Panning | 99.9% busy | 34% busy |

It read the clock about 150,000 times per frame. Graphics load is light: about 140 draw calls and 53,000 triangles. This wasn't measured on an iPhone, but it runs the same game code.

**Why:** in Godot 4.5.1 single-threaded web builds, [`OS_Web::add_frame_delay`](https://github.com/godotengine/godot/blob/4.5.1-stable/platform/web/os_web.cpp#L199) calls [`OS::add_frame_delay`](https://github.com/godotengine/godot/blob/4.5.1-stable/core/os/os.cpp#L684). That tries to sleep, but the browser's main thread can't, so it loops until time is up. `Engine.max_fps` and low processor mode both trigger it. `max_fps = 30` is the likely one here, but that's a guess without seeing the scripts.

**Fix:**

1. On web, set `Engine.max_fps = 0` and `OS.low_processor_usage_mode = false`.
2. Limit frames in `farm.js` instead, before `game.js` loads:

```js
const raf = window.requestAnimationFrame.bind(window);
let next = 0;
window.farmFps = 30; // lower this when nothing is moving
window.requestAnimationFrame = cb => raf(function tick(t) {
  if (t < next - 2) return raf(tick);
  next = Math.max(next + 1000 / window.farmFps, t);
  cb(t);
});
```

Both steps are needed. With `max_fps` still set, the spinning stays.

**To check it worked:** record a few seconds in Chrome DevTools > Performance with the farm sitting still. The main thread should be mostly idle.

**Smaller win for later:** the farm still redraws 10 to 17 times a second when nothing is moving.

## 2. Blurry text

`size()` in `farm.js` caps the whole canvas at about 740,000 pixels, so menu text on an iPhone-sized screen is drawn at about half sharpness per side. The 3D view already renders at its own lower resolution, so try raising the canvas size for the menus and keeping the 3D where it is. Check the heat again afterwards.

## 3. Menus: show, don't tell

The menus are walls of text, and the important things are buried. On one farm:

- **Family health was down to 29%**, cutting crew efficiency to 78%. The farm view doesn't show it.
- **$1,528.64 of food had spoiled.** That total is far down the Budget page.
- **A ripe bed was waiting because the only grower was L1** and harvesting needs L2. The farm view just said "Idle".
- **"Room to spend today"** is the most useful money number, and it's only in Budget.

The clickable mockup ([mockup.html](mockup.html)) keeps every feature and moves it somewhere easier to find:

- Six picture tabs in place of the overlapping menus: Farm, Grow, Sell, Crew, Build, Home.
- The farm fills most of the screen. One slim bar shows the next job, and pins show only where something needs attention.
- The old Farm menu is still there. On the farm, the first tab reads Menu and opens it.
- Game speed (1×, 5×, 15×, 90×) is always one tap away on the farm.
- Demand is the first page under Sell, and a bubble under the stand shows what people want.
- Details open in a panel when you tap something, so nothing is a wall of text.
- Locked features stay visible and say what opens them.
- A search button finds any feature by its old or new name.

## 4. Small bugs

- The main panel can contradict itself: "Carrying 300 · Take to intake" above a "Sell 3 lb Beans" button.
- Broken characters (an empty box) show in "Price scenarios" and "Compare start dates" in Budget, and on every "Original" button in Customize homestead.
- "Next" zooms to a bed, then the bottom panel covers half of it.
- On a PC, menu buttons stretch across the whole screen.
- The Produce page pushes "Hire · Produce · $90" when the problem is harvesting. New hires look like L1 apprentices, who couldn't harvest either.
- "Farm pond unlocks at 5 acres" is dark text on a dark background, so it's nearly invisible.
- Sales > Orders hides five more tabs inside it: Demand, Buyers, Contracts, Boxes and History.
