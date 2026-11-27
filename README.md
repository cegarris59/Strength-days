# Strength Days: a two-day strength plan

Two workouts a week:

- **Day 1, Posterior chain** (back of the body): hamstrings, glutes, upper and lower back, biceps and calves
- **Day 2, Anterior chain** (front of the body): quads (squats, step-ups), chest (presses and flies), shoulders, triceps and core

You choose the exercises for each day once, and you can change them any time.
Then press **Start**. The app takes you through every set, times your rests and
holds, says out loud what's next, and keeps a log of your progress.

- It doesn't need the internet once it's open.
- It doesn't use AI, accounts, or ads.
- Everything is saved **only on your own device**.

---

## How it works

| Screen | What it does |
|---|---|
| 🏠 **Home** | Shows which day is up next, and whether you've done Day 1 and Day 2 this week |
| 1️⃣ **Day 1** | Your posterior chain exercises. Change sets, reps, hold time and weight; swap, add, remove or reorder exercises. |
| 2️⃣ **Day 2** | The same, for your anterior chain exercises |
| 📈 **Progress** | Your workout log, plus "How far you've come": your first time vs. your latest for every exercise |
| ⚙️ **Settings** | Your name, lb or kg, rest times, **text size**, light/dark colors, sounds and voice, and backups |

### Making an exercise harder (or easier)
Each exercise on the Day 1 and Day 2 screens has **−** and **+** buttons for:

- **Sets** (starts at 3)
- **Reps**
- **Hold**: for exercises like the plank or wall sit, this is how long you hold.
  For other exercises it's a pause in each rep (for example, squeeze for 2 seconds
  at the top of a bridge). Set it to 0 for no pause.
- **Weight** (for dumbbell and machine exercises). You can also tap the box and type a number.

Changes are saved straight away. At the end of each workout you get the same
**+ / −** buttons, so if something felt easy you can bump it up for next time.

There's also a **Notes for myself** box on each exercise, for things like
"seat height 4" or "green band". The note shows during your workout.

### Choosing exercises
On Day 1 or Day 2, tap **⇄ Swap** to replace an exercise, or **➕ Add an exercise** at
the bottom. You can filter the list by **Dumbbells, Band, Machine** or **Bodyweight**.
Tap **ⓘ How to** on any exercise for step-by-step instructions.

There are 39 exercises for Day 1 and 36 for Day 2.

### During a workout
- **Rep exercises:** do your reps, then tap **✓ Set done**. A rest timer starts automatically.
- **Hold exercises:** get into position, tap **▶ Start hold**, and the timer counts down.
- During rests you can tap **+15 sec** or **Skip rest**.
- **Back**, **Skip** and **✕ End** are always there. If you end early, you can save what you did.
- The screen stays on during a workout, on most phones.

---

## How to open it

### Quickest way: on a computer
Download the `exercise-app` folder and double-click **`index.html`**. It opens in
your web browser and works straight away.

### On a phone or tablet (recommended)
To use it on a phone and add it to your home screen like a normal app, the folder
needs to be on a website. **Netlify Drop** is a free and easy way to do this:

1. On a computer, go to **https://app.netlify.com/drop**
2. Drag the whole `exercise-app` folder onto the page.
3. It gives you a web address like `https://something-random.netlify.app`.
   (Create a free account when it asks, so the address doesn't expire.)
4. Open that address on your phone.
5. Add it to your home screen:
   - **iPhone/iPad (Safari):** tap the Share button (square with an arrow), then **Add to Home Screen**.
   - **Android (Chrome):** tap the ⋮ menu, then **Add to Home screen** or **Install app**.

From then on it opens from its own icon and works without internet, even at the gym.

---

## Keeping your progress safe

Your plan and history live inside the browser on the device you use. That means:

- If you use it on your phone **and** your computer, each keeps its own separate copy.
- Clearing your browser's data, or deleting the app from your home screen, can erase it.

So every few weeks, go to **Settings → Download a backup**. To move to a new
device, open the app there and use **Settings → Restore a backup**.

---

## Changing the app yourself (no programming experience needed)

Everything is in one file: **`index.html`**. Open it in a plain text editor
(Notepad on Windows, TextEdit on Mac in plain-text mode, or the free
[VS Code](https://code.visualstudio.com/)). The parts you're most likely to change
are clearly labeled near the top of the `<script>` section.

**Keep a copy of the original `index.html` before you start**, so you can always go back.

### Add or change an exercise
Search for **`2. EXERCISE LIBRARY`**. Each exercise looks like this:

```js
'db-fly': {
  name: 'Dumbbell chest fly', day: 'anterior', group: 'Chest', equip: 'db', type: 'reps', reps: 10, hold: 0, weight: true,
  how: ['Lie on a bench (or the floor) holding dumbbells above your chest, palms facing each other.',
        'With elbows slightly bent, open your arms out wide in an arc.',
        'Stop when you feel a stretch across your chest.',
        'Bring the weights back together, as if hugging a big tree.'],
  tip: 'Use lighter weights than for presses. Keep the slight bend in your elbows the whole time.'
},
```

- `day`: `'posterior'` for Day 1 or `'anterior'` for Day 2
- `group`: which heading it's listed under (for example `'Glutes'` or `'Chest'`)
- `equip`: `'db'` (dumbbells), `'band'`, `'machine'` or `'body'`
- `type`: `'reps'`, or `'hold'` for timed holds like a plank
- `reps` and `hold`: the starting numbers (`hold` is in seconds)
- `perSide: true`: add this if it's done on each side
- `weight: true`: shows a weight box

To add a new one, copy a whole block (from the name in quotes down to the `},`),
paste it below, and change the first word in quotes to something new, like `'my-row'`.
If your text has an apostrophe, put a backslash before it: `don\'t`.

### Change the starting plan
Search for **`3. YOUR STARTING PLAN`**. This is only used the very first time
(or after **Settings → Go back to the starting exercises**).

### Change the colors
Search for **`COLORS`** at the top of the file. `--primary` is the main green,
`--day1` is the purple for Day 1, and `--day2` is the orange for Day 2.

### After making a change
Save the file and refresh the page. If you're using Netlify, drag the folder onto
your site's **Deploys** page again to update the phone version.

---

## Files in this folder

| File | What it is |
|---|---|
| `index.html` | The whole app: screens, exercises and styling |
| `manifest.json` | Lets phones install it as an app with a name and icon |
| `sw.js` | Lets it open without internet once it's been visited |
| `icon.svg`, `icon-*.png` | The app icon |

---

*Please check with your doctor before starting a new exercise routine. Warm up first,
choose weights you can control for every rep, and stop if you feel pain, dizziness,
chest pain, or shortness of breath.*
