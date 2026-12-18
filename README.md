# Teldeniya Bus Stop · Timetable

A bus timetable website for **Teldeniya Bus Stop**, in English, Sinhala and Tamil (සිංහල · தமிழ்). It covers buses towards **Kandy** and **Mahiyangana**.

**Live site:** https://kavinda-kalum.github.io/teldeniya-bus/

Built from my own Figma design as a static site (HTML, CSS and JavaScript). It needs no build step and no frameworks.

---

## Features

- **Full timetable.** 54 services: 20 towards Kandy and 34 towards Mahiyangana.
- **Three languages.** English, Sinhala and Tamil. The site remembers each visitor's choice.
- **Time picker.** Visitors choose a time and see only the buses from that time onward.
  - **Now** uses the current Sri Lanka time (UTC+05:30) and updates on its own.
  - **All day** shows the full timetable.
  - The first bus in each direction is marked **Next**.
- **Service classes.** Each class has its own colour: Luxury, Semi, Normal, CTB and Private.
- **Time markers.** A filled dot means a published time, and a ring means an estimated time.
- **Responsive layout.** Two columns on desktop and one column on phones.

---

## Project structure

```
teldeniya-bus/
├── index.html        # Page layout, styles, translations and time-picker logic
├── data.js           # Timetable data (all 54 services)
├── README.md
└── assets/
    ├── aurora.jpg     # Background
    ├── bus-icon.png   # Logo icon and favicon
    └── bus-photo.png  # Bus photograph
```

---

## Run it locally

Double-click `index.html` to open it in your browser.

You can also serve it locally:

```bash
# Python
python -m http.server 8000
# then open http://localhost:8000
```

---

## Deploy to GitHub Pages

### 1. Create the repository
1. Sign in to GitHub as **kavinda-kalum**.
2. Click **+** → **New repository**.
3. Name it `teldeniya-bus`, choose **Public**, and leave "Add a README" unticked.
4. Click **Create repository**.

### 2. Push the code
Open a terminal in the project folder, where `index.html` is, and run:

```bash
git init
git add .
git commit -m "Teldeniya bus timetable site"
git branch -M main
git remote add origin https://github.com/kavinda-kalum/teldeniya-bus.git
git push -u origin main
```

### 3. Turn on GitHub Pages
1. In the repo, go to **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then click **Save**.
4. After 1–2 minutes the site is live at:
   **https://kavinda-kalum.github.io/teldeniya-bus/**

---

## Update the site

After changing any file, run:

```bash
git add .
git commit -m "Describe your change"
git push
```

GitHub Pages redeploys on its own within about a minute.

---

## Edit the timetable

All services are in `data.js`. Each entry looks like this:

```js
{"d": "kandy", "t": "05:30", "p": true, "c": "ctb",
 "r": {"en": "Teldeniya → Trincomalee", "si": "තෙල්දෙණිය → ත්‍රිකුණාමලය", "ta": "தெல்தெனிய → திருகோணமலை"}}
```

| Key | Meaning | Values |
|-----|---------|--------|
| `d` | Direction | `"kandy"` or `"mahi"` |
| `t` | Time (24-hour) | `"HH:MM"`, e.g. `"07:05"` |
| `p` | Time type | `true` = published (filled dot), `false` = estimated (ring) |
| `c` | Service class | `"lux"`, `"semi"`, `"norm"`, `"ctb"`, `"priv"` |
| `r` | Route name | One per language: `en`, `si`, `ta` |

- Keep entries in time order within each direction.
- The service counts update on their own.

---

## Edit text and translations

All interface text is in `index.html`, in the `STR` object near the bottom. It has one block each for `en`, `si` and `ta`. Change the words there.

> The Sinhala and Tamil labels for the time picker ("Buses from", "Now", "All day", "Next" and the "no more buses" message) were added after the Figma design. Ask a native reader to check them.

---

## Link options

Add these to the end of the site link:

| Link | Opens |
|------|-------|
| `?lang=si` | Sinhala |
| `?lang=ta` | Tamil |
| `?time=17:00` | Buses from 5:00 PM |
| `?time=all` | Full day's timetable |
| `?lang=si&time=08:00` | Sinhala, buses from 8:00 AM |

Example: https://kavinda-kalum.github.io/teldeniya-bus/?lang=si&time=08:00

---

## Troubleshooting

**`Repository not found` when pushing**
- Make sure the repo `teldeniya-bus` exists under **kavinda-kalum**.
- Check that the remote address is right:
  ```bash
  git remote -v
  git remote set-url origin https://github.com/kavinda-kalum/teldeniya-bus.git
  ```
- Windows may be signed in with a different GitHub account. Open **Credential Manager → Windows Credentials** and remove `git:https://github.com`. Push again and sign in as kavinda-kalum.

**`remote origin already exists`**
- Use `git remote set-url origin <url>` instead of `git remote add`.

**Site shows 404 or a README page instead of the site**
- `index.html` must be at the **top level** of the repo, not inside a subfolder. If it's in a subfolder, move it up:
  ```bash
  git mv teldeniya/index.html .
  git mv teldeniya/data.js .
  git mv teldeniya/README.md .
  git mv teldeniya/assets .
  git commit -m "Move site files to root"
  git push
  ```
- Check that **Settings → Pages** is set to `main` / `(root)`.

**Changes don't appear**
- Wait 1–2 minutes, then do a hard refresh (Ctrl + F5).

---

## Notes

- The timetable comes from the supplied reference. It is **not live tracking**.
- Times are Sri Lanka time (UTC+05:30).
- Fonts: Inter, IBM Plex Mono, Yaldevi (Sinhala) and Noto Sans Tamil, loaded from Google Fonts.

---

**Author:** Kavinda Kalum · BSc (Hons) IT undergraduate, SLIIT
[LinkedIn](https://www.linkedin.com/in/KavindaKalum) · [GitHub](https://github.com/kavinda-kalum)
