# Making a game fully autosplit with ScreenSplit

ScreenSplit never reads game memory. It watches **parts of the screen** and reacts when something
appears or disappears there. Making a game "fully autosplit" means answering four questions with
things you can see on screen:

| Question | Example answer |
|---|---|
| When does the run **start**? | The title screen logo disappears |
| When does each segment **split**? | A "LEVEL COMPLETE" banner appears |
| When should the run **reset**? | The title screen logo appears again |
| When is the game **loading**? (optional, for load removal) | The screen is black, or "Loading" is shown |

Every answer becomes a **condition** (something to look for) and a **trigger** (what to do when it
appears or disappears). Set them up once and save them as a **profile**, a folder you can zip up and
share with other runners.

---

## 0. Before you start

- **Run the game in windowed or borderless-windowed mode.** Exclusive fullscreen usually can't be
  captured.
- **Leave capture on Graphics Capture** (the default, *Settings → Screen capture*). It gets every
  frame the game draws, works with modern DirectX/Vulkan games, keeps working when other windows
  cover the game, and stamps every split with the exact frame time. The two older methods are only
  fallbacks for systems where Graphics Capture isn't available.
- **Use the same resolution and aspect ratio for setup and runs.** Regions are stored as fractions
  of the window, so changing the size is fine, but changing the aspect ratio (16:9 → 4:3) breaks them.
- **Text conditions use the OCR built into Windows.** It needs an OCR-capable language installed
  (*Windows Settings → Time & language → Language*). English is usually there already.

Hotkeys (change them in *Settings*):

| Key | Action |
|---|---|
| Numpad 1 | Start / Split |
| Numpad 3 | Reset |
| Numpad 8 | Undo split (your rescue button if a split fires by mistake) |
| Numpad 2 | Skip split |
| Numpad 5 | Pause |

Each action can also get a **controller button**: in *Settings → Hotkeys*, click the box in the
*Controller* column and press the button. Xbox, PlayStation, Switch Pro and most other controllers
work, while the game has focus. The game still sees the button, so pick one it doesn't use (the
touchpad, Share / Back, a stick click…).

Everything else is in the **right-click menu** on the timer.

---

## 1. Make your splits

1. Right-click the timer → **Games → ＋ New game or category…**
2. **Game:** pick it from the dropdown, or choose **＋ Add new game…** and type its name.
   **Category:** e.g. `Any%`. Add one row per segment (**Add**, **Insert above**, **Move up/down**).
   Leave the time columns empty; they fill in as you run.

   <p align="center"><img src="images/splits-editor.png" width="560" alt="The Edit splits window: game, category, segments with PB and best-segment times, and the speedrun.com link with rules"><br>
   <sub>Edit splits. The times fill in by themselves as you run; the speedrun.com box is covered in §9.</sub></p>

3. Click **Save**. That's it: ScreenSplit files everything into your **game library** for you:

```
Documents\ScreenSplit\
  Celeste\
    Any%.splits.json          your splits, PB, golds, history
    Any% autosplitter\        your autosplit profile (made in step 2)
    icon.png                  optional: an icon for the header until the game has run
```

The **game's icon** in the timer's header comes from the game itself: while its autosplitter is loaded,
ScreenSplit shows the icon of the game process it found, and switches if that process changes. When
the game is closed it keeps showing the last one it saw. Until the game has run once, the header shows
an `icon.png` from the game's folder (shared autosplitters bring one), or else the game's initials.

In the right-click menu, **Games** has a folder for each game with its categories inside, and **Last 5** has the last five you opened. One click switches.
ScreenSplit reopens the last one on the next launch. Renaming the game or category in *Edit splits*
moves the file for you. The library location can be changed in *Settings*.

**Just want a timer?** Right-click → **Games → No splits (timer only)** hides the splits, header, info tiles and status, and the window shrinks to the timer. The start/split key starts it and then stops it, undo starts it again, reset clears it, and nothing is recorded. ScreenSplit opens this way until you turn it off the same way or pick a game.

**Coming from LiveSplit?** Right-click → **Splits → Import from LiveSplit (.lss)…** brings over your segments,
PB, best segments, attempt count and attempt history, straight into the library.

**Going the other way** (LiveSplit, or uploading to splits.io): right-click → **Splits → Export to LiveSplit
(.lss)…** writes the same things back out, including every attempt's segment times.

**Someone already made an autosplitter for your game?** Double-click their `.screensplit` file (or
drop it on the timer, or right-click → Autosplitter → **Import autosplitter…**). Its checks,
reference images and segment names go straight into your library and it's ready to run. If you
already have splits for that category, your times are kept and only the autosplitter is replaced.

## 2. Create the autosplit profile

1. Right-click → **Autosplitter → New profile…**. The profile folder is created automatically next to
   the splits; if one already exists for this game and category, it's opened instead.
2. The **profile editor** opens. The autosplitter is paused while the editor is open, so nothing
   fires by accident.

## 3. Point it at the game

1. Start the game.
2. In the editor, pick it from **Capture** (click **↻** if it isn't in the list).
   The live preview appears on the left.
3. **Process** and **Title contains** fill in automatically. These are how the timer finds the game
   later:
   - **Process** is the exe name without `.exe`. It's the most reliable, so keep it.
   - **Title contains**: if the title changes (version numbers, FPS counters), shorten it to the
     part that never changes, or clear it and rely on Process.

**Game not in the list, or its preview stays black?** Some anti-cheats hide the game's window or
block capturing it. Pick a **Whole screen** from the top of the **Capture** list instead, and play
the game fullscreen or borderless on that screen. Regions are then parts of the whole screen, so
keep the game's resolution and window position the same. Process and Title contains are optional
then; they're only used to show the game's icon.

## 4. Plan before you click

Play through the game once and note what is on screen at each moment you need. Good signals:

- **Look identical every time**: fixed banners, icons, logos, menu headers.
- **Sit in the same place on screen.**
- **Show up for at least a few frames.**

Avoid:

- **Changing content**: text over a moving background, timers, or anything that animates. For
  images, hide those parts with transparency (see §5).
- **Shared looks**: a signal that also appears somewhere else in the game, for example the same
  banner for a mid-level checkpoint. Use a per-segment override (§6) or a different signal.

Write yourself a small table:

| # | Moment | What's on screen | Type |
|---|---|---|---|
| start | Leave title screen | Title logo disappears | Image |
| 1–7 | Chapter done | "CHAPTER COMPLETE" text | Text |
| 8 | Final boss | Credits text | Text |
| reset | Back at title | Title logo appears | Image |
| loads | Loading | Black screen | Black screen |
| loads | Door opening | Picture freezes | Frozen picture |

One condition can serve several triggers. In this example the title logo does both start
(disappears) and reset (appears).

### Not sure what to look for? Split by hand first

Leave the autosplitter on and do a run with your split key wherever no trigger is set up yet. Each
time you start or split by hand like that, ScreenSplit keeps **the last 2 seconds of the game**
(about 16 pictures, plus half a second after) in the profile's `shots` folder. It keeps one set per
split and replaces it on the next run. Turn it off under right-click → **Autosplitter →
Screenshots of manual splits**.

Then open the editor: the **📷 Split pictures** list next to the preview (beside **Freeze** on
Windows, above the preview on Linux) shows every set, e.g. *Split 3 · Forest · 21:14*. Pick one and
the preview shows those pictures instead of the live game. Move the slider to the moment that
should have split (*0.4 s before*, *at the split*…), drag a region and capture a reference, exactly
as on the live game. **● Back to live** returns to the game (on Linux it's the first entry of the
list).

This needs a profile that knows the game's window, so the autosplitter can watch it.

## 5. Add the conditions

### Image condition (most reliable)

1. Click **+ Image**.
2. **Name** it something readable, like *Title logo*. The **Id** is the internal name; letters,
   digits, `-` and `_` only.
3. **Drag a rectangle** over the preview around the thing to detect. **Keep it tight.** A region
   that is mostly plain background tells you less about the thing you want.
4. Get the game to show the thing, then click **📷 Capture reference**. **Live score** should now
   read about **1.000**.
   - **Thing only shows for a moment?** Play normally, and right after it appears press **F8**. This
     works while you're in the game and doesn't take focus. The preview freezes; alt-tab to the
     editor, drag the slider under the preview back to the exact frame (up to ~10 s), and capture
     from there. **F8** again (or *Back to live*) resumes.

     <p align="center"><img src="images/editor-freeze.png" width="760" alt="The preview frozen with F8 and scrubbed 3.2 seconds back to the frame where the LEVEL COMPLETE banner was on screen"><br>
     <sub>Frozen with F8 and dragged back 3.2 s to the frame with the banner.</sub></p>
5. **Set the threshold.** Let the thing appear and disappear once or twice. The purple box under
   the live score watches the scores and says e.g. *Not matching ≤ 0.000, matching ≥ 0.990 → suggested
   0.890*. Click **Use**. If it says there's no clear split, the region is too loose or something in
   it moves; tighten it or erase the moving parts (next step). The dot turns green when it matches.

   The score is the lower of two checks, shown under the live score as e.g. *colour 0.991 · shape
   0.420*. **Colour** is how close the colours are. **Shape** is whether the light/dark pattern lines
   up. Shape is what stops look-alikes: a dark scene or a fade to black can match a black load
   screen on colour alone, and so can one menu and another drawn in the same style. A real match
   scores high on both. If the real thing keeps scoring low on shape because part of it changes
   every time, erase that part (next step), or as a last resort tick **Colours only**.

   <p align="center"><img src="images/editor-image.png" width="760" alt="The profile editor: live preview of the game on the left with the Title logo region outlined in green, and on the right the captured reference, threshold, live score 1.000 and the suggested threshold with a Use button"><br>
   <sub>An image condition on the title logo: the green box is matching (live score 1.000), and the purple box suggests a threshold.
   The game in these screenshots is a made-up demo, Block Quest.</sub></p>

6. Optional, but strong for anything that changes: the reference is saved as
   `<profile>\images\<id>.png`. Open it in Paint.NET, GIMP or Photoshop and **erase** the parts that
   change, such as numbers, animated sparkles or a moving background. Transparent pixels are
   ignored. Then click **Load PNG…** and pick the edited file.

### Text condition (OCR)

1. Click **+ Text** and drag a rectangle around the text. Leave a little margin around the
   letters, and keep other text and busy scenery out of the box.
2. In **Look for**, type the words, e.g. `chapter complete`.
   - **contains** (default) is best, because OCR often adds stray punctuation.
   - **equals** must match the whole box. **regex** is for patterns like `chapter\s*\d`.
   - Matching ignores case unless you tick **Case sensitive**.
   - **Allow OCR mistakes** (on by default) ignores spaces and punctuation, treats look-alikes
     such as O/0, l/1/I and S/5 as the same, and lets one wrong letter through in words of 4–7
     letters (two in 8–13). Turn it off if two different screens only differ by one letter.
3. **Auto clean-up** (on by default) enlarges the text, boosts the contrast, makes it dark on light,
   adds a margin and tries a black/white, a grey and a colour version on every read. **What the
   OCR sees** shows the black/white version, and the text under it is what was read.
4. The dot turns green when the recognised text matches.

   <p align="center"><img src="images/editor-text.png" width="760" alt="A text condition around the LEVEL COMPLETE banner; What the OCR sees shows the cleaned-up black and white text and the reading LEVEL COMPLETE"><br>
   <sub>A text condition on the banner. <i>What the OCR sees</i> shows the cleaned-up image and what was read.</sub></p>

If it still reads nothing, turn **Auto clean-up** off and tune by hand: **Invert colors** for light
text on dark, **Upscale ×3–4** for small text, **Black/white at** for busy backgrounds (move the
slider until the letters are clean).

OCR is slower than image matching. It reads about 4 times per second by default, in the background,
so it never holds up image conditions. Text splits are stamped with the frame the text was read
from, so they land within ~¼ s; image splits land on the exact frame. Use images for anything
timing-critical, and text where the wording matters.

### Black screen and frozen picture (no picture needed)

Most load screens are either one plain colour or a picture that stops moving. Two condition types
check for that without a reference image:

- **+ Black screen**: true while the region is one colour. It starts on the whole screen in black,
  which fits most load screens as is. For a white or coloured one, show it in the preview and
  click **Pick from preview**. **Tolerance** is how far each colour channel may be off (16 by
  default); the **threshold** is the share of the region that must be that colour (0.98).
- **+ Frozen picture**: true once the region has not changed for **Still for** milliseconds (500 by
  default). Good for loads that freeze the last frame, or doors and elevators that hold one
  picture. Pause menus and still cutscenes freeze too, so pick a region that always moves during
  play rather than the whole screen when you can.

The live line under each one says what it sees, e.g. *99.7 % of the region is #000000: true* or
*100.0 % unchanged · not moving for 0.3 s of 0.5 s*.

### Colour change (hit flashes and health bars)

**+ Colour change (hit flash, health bar)** is true for a moment each time the region's average
colour suddenly jumps. It is made for counters (below):

- A **hit flash**: leave it on **a sudden move toward this colour** with #FF0000 (red). The
  whole screen works; an edge works better if the game only tints the edges.
- A **health bar**: drag the region onto the bar, **Pick from preview** while the bar is full and
  choose **a sudden move away from it**. Each chunk the bar loses counts once.

**Amount** is how big the jump must be (24 by default). The live line shows the biggest jump of
the last 5 seconds, e.g. *biggest sudden move toward #FF0000 in the last 5 s: 61 · counts from 24*:
take a hit, read the number and set the amount a little below it. Fades and a bar filling back up
are slow, so they never count.

### Useful extras

- **Invert (true when NOT matching)** flips a condition, e.g. "HUD is not visible".
- **Duplicate** copies a condition, handy for the same banner at another position.
- Hover the conditions list: every condition shows its live score or text, so you can watch them
  all while you play.

## 6. Wire up the triggers

Under **2. Triggers**:

| Field | Meaning |
|---|---|
| **Start the timer when…** | Condition + *appears* or *disappears* |
| **+ or another condition** | Under any trigger: also fire on this other condition. Use it when a split can happen for more than one reason |
| **Split when…** | The default split check, used for every segment without its own |
| **Reset when…** | Optional; resets the run, keeping golds and the attempt |
| **appears / disappears** | Fire when the condition becomes true, or becomes false |
| **hold (ms)** | It must stay that way this long first. Filters out flickers and one-frame flashes |
| **delay (ms)** | Wait this long after it fires, then act. Use it to line up with your game's official timing rules |

<p align="center"><img src="images/editor-triggers.png" width="420" alt="The Triggers section: start when Title logo disappears, split when Level complete appears, no reset check, and the per-segment split checks for five segments"><br>
<sub>Start when the title logo disappears, split every segment when "Level complete" appears.</sub></p>

Rules to know:

- **A trigger only fires on a change.** If the banner is already on screen when a split becomes
  active, it has to disappear and come back first. Two splits on one long banner can't happen by
  accident.
- **After any split, start or reset**, whether automatic or by hotkey, nothing fires for a short
  pause (1000 ms by default, under *5. Fail-safes*).
- Every trigger shows a sentence under it saying what it does, e.g. *Splits every segment when
  "time SE" appears.*
- **Several reasons to split?** Click **+ or another condition** under the trigger and pick the
  other one, e.g. *Level complete* or *Boss defeated*. Whichever appears first splits, and the
  event log names it. Click **✕** to remove one. This works for start, reset and per-segment checks
  too.
- **Per-segment split checks** (expand the section) list every segment with what ends it. Pick a
  condition to give a segment its own check. Example: chapters 1–7 split on "CHAPTER COMPLETE", the
  last one on the credits. Leave the rest on *↳ use the default split check*.

### Fail-safes (no double splits)

Under **5. Fail-safes** in the editor. The defaults are on for every profile:

| Setting | Default | What it stops |
|---|---|---|
| **Must be gone before it can fire again** | 1000 ms | A check that blinks off for a moment (an OCR misread, a flicker, a fade) and comes back counting as a second appearance |
| **Same trigger can't split again within** | 10 s | The split trigger that just fired firing again right away: the same screen coming back, or a look-alike screen right after it matched by another of the trigger's checks (a results screen with two pages). Profiles saved by older versions keep their 3 s: raise it to 10. Lower it only if a segment can be shorter |
| **Shortest possible segment** | 0 s (off) | Any automatic split this early into a segment. Set it a bit below your fastest segment |
| **Pause after any start/split/reset** | 1000 ms | Anything firing right after an action |

Every split a fail-safe ignores shows up in the event read-out with the reason (Windows).

- **Start with an empty reset trigger** until everything else works. An over-eager reset is the
  most annoying mistake. Undo can't bring back a reset run.

## 7. Load removal (optional)

Most games have **more than one kind of load screen**: a black screen between levels, a
"Loading" label after a death, a door that holds the picture. Add each one; there is no limit.

**Let ScreenSplit find them.** Under **3. Load removal**, click **🔍 Find load screens** and play
through a few loads: a level change, a door, a respawn. The list below fills with what looked like
a load screen: black or one-colour screens and frozen pictures, each with a small picture, how
often it showed and for how long. Click **Add** on the real ones; each becomes a condition and a
load screen in one go. Seen often and for a while is a good sign; seen once may be a pause or a
cutscene. On Windows the scan also reads the screen now and then and lists **"Loading"**-type
texts.

**Or set them up by hand:**

1. Make a condition for each kind of load screen: a **Black screen** check (§5), the game's
   **Loading** text, a **Frozen picture** for a door or elevator, or an image of a load screen that
   always looks the same. If a spinner or a "Loading" label only shows some of the time, erase it
   from the PNG (§5, step 6), or the shape check will see the screen as different whenever it shows.
2. Under **3. Load removal**, click **+ Add a load screen** and pick its condition, then
   **+ Add another load screen** for the next one. Click **✕** to remove one.
3. On the timer, right-click → **Timing → Game Time** if your category uses load-removed
   time.

Game time pauses for exactly as long as any of these conditions is true. When one load screen
fades into another (black, then "Loading"), that counts as one pause, not two. The timer shows the
other time in a pill under the method label, plus a **LOADING** pill while it's paused.

### Counters: deaths, hits and damage (optional)

ScreenSplit can count what the screen shows during a run, so you don't have to press a key for
every death. Each count goes to the split you're in.

The quick way, with nothing to set up by hand:

- **+ Deaths (automatic)** adds a **Deaths** counter that goes up whenever "You died", "Game over",
  "Wasted", "Mission failed" and the like show anywhere on screen (it needs OCR).
- **🔍 Find deaths & hits** watches the preview while you play. Take a few hits and die once or
  twice: red hit flashes and health bars losing a chunk show up in a list with a picture and how
  often each was seen (on Windows also death screens and damage numbers it can read). Click
  **Add** on the right ones: each becomes a condition and goes into the counter named on it
  (**Hits**, **Deaths** or **Damage**), made if you don't have it yet.

Or set one up yourself:

1. Make a condition for what to count: an **Image** of the "You died" screen, a **Colour change**
   for a hit flash or a health bar, or a **Text** check over the place the game shows a damage number (§5).
2. Under **Counters — deaths, hits, damage**, click **+ Add a counter**, give it a name (Deaths,
   Hits, Damage) and pick the condition. **+ or another condition** adds more reasons to count.
3. Choose **adds one** to count each time the condition appears, or **adds the number read** for a
   text check over a damage number: `1,240` adds 1240.
4. **gap** (default 1000 ms) keeps one death screen, or one damage number read twice,
   from counting twice. Raise it if the game shows the same thing for a long time.

Counts only happen while the timer runs, not while it's paused or after the run ends. Each count
shows in the event read-out (`+1 Deaths ← “You died” appeared`), so a test run (§8) shows you
right away whether it counts what it should.

On the timer, each split shows its counts (`D2 H5`) and a line under the timer shows the run's
totals against your PB's, red when you're above it. Upcoming splits show the PB's counts, dimmed.
Missed one, or counted one too many? Right-click the timer → **+1 Deaths** or **Undo last count**.

## 8. Test it without doing a real run

Under **4. Test run** in the editor, click **Start test run** and play through the game. A practice
timer runs your triggers against the live game and logs every action with the reason, e.g.:

```
   1.265  ✓ SPLIT 1 · Forest  ← Level clear appeared
   0.003  ▶ START  ← Title screen disappeared
```

Your real splits aren't touched. Changes to triggers apply to the test immediately, so you can fix a
trigger and keep playing. The log also shows every change the autosplitter sees on the checks it
is watching (`·  "time SE" appeared · reads "Time Elapsed 12:03"`) and every split a fail-safe
ignored (`⛔ ignored split ← "time SE": same trigger split 1.2 s ago`).

<p align="center"><img src="images/editor-test.png" width="760" alt="A test run in progress: segment 3 of 5, waiting for Level complete to appear, with a log of the start, two splits and the load-removal pauses"><br>
<sub>A test run two levels in: it started when the logo went away, split on each banner and paused for the loading screens.</sub></p>

**During real runs**, right-click the timer → **Autosplitter → Event log…** for the same read-out.
It can stay open next to the timer, and **Save…** writes it to a text file you can share when
something split wrong.

- **No start trigger?** (You start runs by hand.) The test timer starts as soon as you click *Start
  test run*.
- While the editor is open, your normal **split / undo / skip / reset hotkeys and controller buttons** drive the test run (the
  split key even starts one), and there are **Start / Split · Undo · Reset** buttons.
- The line above the log always says what it's waiting for and what that condition sees right now,
  e.g. *Waiting to split: "Level clear" to appear (now: not matching, 0.62)*. If it says *"it already
  looks that way, so it must go away once first"*, that's the rule that stops double splits.

## 9. Save and run

1. Click **Save** (or Ctrl+S) and close the editor.
2. The status pill at the bottom of the timer should turn **green** and show the game and fps.
   - **Red "Waiting for …"**: the game window isn't found. Check Process / Title contains.
   - **Yellow with a message**: a condition has a problem, e.g. a missing reference image or OCR
     not available.
3. If a split ever fires early during a real run, press **Undo** and keep going, then fix that
   condition afterwards (right-click → **Autosplitter → Edit profile…**).

<p align="center"><img src="images/timer.png" width="300" alt="The timer mid-run: splits with deltas, a gold in yellow, the game time in green because the run is ahead, six info tiles including the world record, and a green status pill reading Celeste · 60 fps"><br>
<sub>Mid-run and ahead of the PB. The green pill at the bottom means the autosplitter sees the game.</sub></p>

**What you compare against.** Right-click → **Compare against**: your **Personal best**, **Best
segments** (your golds back to back), **Average segments** (each segment's average over your last 20
clean runs of it), your **Latest run** or the **World record** (below). The split times, deltas and
timer colour follow it; a new PB is still a new PB. You can also give **Switch comparison** a key or controller button in *Settings →
Hotkeys*.

**What's under the timer.** *Settings → Layout* picks up to six info tiles (previous segment, PB, sum
of best, best possible time, current pace, possible time save, current segment, finished runs, world
record), how
many splits the list shows (a fixed number makes the window fit them exactly, like a LiveSplit
layout) and whether the final split always stays visible at the bottom. It can also show the category's
rules in a small panel under the timer.

<p align="center"><img src="images/settings-layout.png" width="480" alt="Settings, Layout section: switches for the info tiles, how many splits are shown, the final split at the bottom, the rules panel and the run summary"></p>

**World record and rules from speedrun.com.** Right-click → **speedrun.com → Link category…** (or the
**speedrun.com and rules** box in *Edit splits*): search the game, pick the category and its
subcategories (e.g. *All Dungeons → Solo, ShB*). ScreenSplit then:
- fetches the **world record** (time and runner) and keeps it up to date, also offline from its cache.
  Compare against **World record** to see your pace against it: speedrun.com doesn't publish split
  times, so the record's time is spread over your segments the way your golds are (the final split
  is the record exactly). Add the **World record** info tile to see it under the timer.
- fills in the category's **rules**, which you can edit. Right-click → **Splits → Rules…** opens them in a
  window you can keep next to the game, *Settings → Layout* can show them under the timer, and the
  OBS overlay has a Rules box that scrolls through them.

ScreenSplit only reads from speedrun.com; it never needs an account.

<p align="center"><img src="images/speedrun-link.png" width="400" alt="The Link to speedrun.com dialog with Celeste found in the search and the Any% category picked"></p>

**After each run** a short summary appears under the timer: reset in which segment (or the final
time), how far ahead or behind you were, your golds, and the segments where you gained and lost
the most. Click it to open that run in the **Analysis** (turn it off in *Settings → Layout*).

<p align="center"><img src="images/run-summary.png" width="300" alt="Run summary under the timer: Reset in Mirror Temple, +0.3 vs PB, a gold in Forsaken City, best and worst segments"></p>

**Analysis** (right-click → **Splits → Analysis…**) looks at your whole history: attempts, finished runs,
playtime, and for every segment its PB, gold, average, median, consistency (±), how much your PB
loses to the gold and how often runs are reset there. Pick a segment to see a chart of every time
you ran it; the **Runs** tab charts your finished runs with your PB over time and breaks down any
run segment by segment.

<p align="center">
<img src="images/analysis.png" width="380" alt="Analysis, Segments tab: PB, gold, average, median, consistency and resets for each segment, and a chart of every Mirror Temple time">
<img src="images/analysis-runs.png" width="380" alt="Analysis, Runs tab: finished runs and the PB over time, and one run broken down segment by segment with its golds">
</p>

**If ScreenSplit or the PC crashes mid-run**, the run isn't lost: it's saved every few seconds and
after every split. On the next start you can continue it (still counting, including the time it
was closed, or paused at the moment it closed), end it there and keep its golds, or discard it.
Unsaved changes to your splits (a new PB, golds) are kept the same way.

**How precise is it?** Every start, split and load change is stamped with the moment the deciding
frame was captured, not when ScreenSplit finished processing it. With Graphics Capture, splits
measured within ±10 ms of the screen change, roughly one frame at 60 fps.

**Showing it on stream.** Right-click the timer:
- **OBS overlay (browser source).** ScreenSplit serves an overlay at `http://localhost:16900/`
  (only this PC can reach it). In OBS: **Sources → + → Browser**, paste that URL and set the size to
  your canvas (1920 × 1080 unless you change it). Right-click the timer → **OBS overlay → Edit layout…** (or click **Edit layout…** in *Settings → OBS overlay*)
  opens the layout editor in its own window, a live preview of the browser source: drag the title, splits, timer, info tiles, world record,
  comparison and rules wherever you want them, resize them by their corner, pick which info tiles
  show, and turn the panels off for text straight over the game. Right-click an element to hide it,
  change its text size, toggle its panel or bring it to the front; **Preview** shows only what OBS
  will show. Changes show up in OBS at once. (**Edit in web browser…** opens the same editor in your
  browser.)
  The port can be changed (or the overlay turned off) in **Settings → OBS overlay**.

  <p align="center"><img src="images/overlay-editor.png" width="760" alt="The OBS overlay layout window: the element list and the selected element's position and size on the left, and the 1920 by 1080 canvas with the title, splits, timer, info tiles, world record and comparison placed on the right"><br>
  <sub>The layout window. The canvas is the browser source; drag the elements around it.</sub></p>

  <p align="center"><img src="images/overlay.png" width="760" alt="The overlay as OBS shows it, on top of the game"><br>
  <sub>The same layout in OBS, over the game.</sub></p>
- **Show both Real and Game time** adds a second big timer for the other timing method, so viewers
  see RTA and load-removed time together.
- **Chroma key (for OBS)** turns the background into one flat colour. In **Settings → Display** pick
  the key colour (green, blue, magenta or any hex) and a style: **Panels** keeps the oz panels
  floating on the key colour (cleanest edges), **Text only** leaves just outlined text. In OBS add a **Window
  Capture** of ScreenSplit, then **Filters → Chroma Key** with the same colour; *Similarity* around
  400 and *Smoothness* around 80 is a good start. Pick the key colour your game uses least.
- **Text** (Settings → Text) makes the timer readable on stream. **Size** scales everything in the
  timer window, and the window grows or shrinks with it. **Colour** sets names, times and labels to
  white, yellow or any hex colour; ahead, behind and gold keep their colours. **Outline** is for chroma
  key **Text only**. A **Solid outline** (the default) is a hard ring of 1–5 px in any colour, so
  the text never touches the key colour and survives a strong key, even at high *Similarity*. A
  **Soft shadow** fades into the key colour and a strong key eats it, along with the text's edges.

## 10. Troubleshooting

| Symptom | Fix |
|---|---|
| Never matches | Region not tight enough or wrong spot; recapture the reference while the thing is on screen; use the suggested threshold |
| Matches when it shouldn't | Use the suggested threshold, tighten the region, or mask changing pixels with transparency. Make sure **Colours only** is off |
| Never matches, *shape* is low | Something in the region changes every time: erase it from the PNG, or tick **Colours only** |
| Splits twice | Open the **event log** to see why; raise **Must be gone before it can fire again** or set a **Shortest possible segment** |
| Text split a bit late | Raise *OCR reads per second* under Advanced, or use an image condition instead |
| Preview is black | Make sure capture is *Graphics Capture*; use borderless windowed instead of exclusive fullscreen. Still black, or the game isn't in the list (some anti-cheats block window capture)? Pick a **Whole screen** under **Capture** |
| OCR sees no text | Make the box a bit bigger than the text; keep **Auto clean-up** on; check an OCR language is installed |
| OCR reads garbage | Keep other text out of the box; keep **Allow OCR mistakes** on; or turn Auto clean-up off and tune by hand |
| Worked, then stopped | Game resolution or aspect ratio changed, or the UI scale changed in the game's settings |
| Wrong window found | Make **Process** more specific; clear **Title contains** |
| Game not in the **Capture** list | Click **↻**. If it still isn't there, pick a **Whole screen** instead (see section 3) |

## 11. Share it

Right-click → Autosplitter → **Share autosplitter (one file)…** saves a `.screensplit` file with your
checks, the reference images they use, your segment names and the game's icon. None of your times
are included. Send it to other runners: they double-click it (or drop it on ScreenSplit) and it's
installed in their library, ready to run. If their game window has a different name, they pick it
once in **Edit profile**. The same profile works in the Linux version. Text conditions may need
small tweaks there because Linux uses a different OCR engine.
