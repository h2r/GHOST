# GHOST in the Robots — project page

Static project page for **"GHOST in the Robots: Real-Time Exocentric Dual-Robot VR
Teleoperation from Onboard Cameras."** No build step — plain HTML/CSS/JS.

Paper: [arXiv:2608.29080](https://arxiv.org/abs/2608.29080) · Code: [h2r/GHOST](https://github.com/h2r/GHOST)

## Run locally

```bash
# from this folder
python3 serve.py          # default port 8000; or: python3 serve.py 9000
# then open http://localhost:8000
```

`serve.py` is a thin wrapper around Python's built-in server that adds HTTP Range
support (so the video streams/seeks properly — Safari needs this) and silences the
harmless `BrokenPipeError` tracebacks you get from `python3 -m http.server` when the
browser stops fetching the video mid-file. GitHub Pages handles all this natively in
production. Plain `python3 -m http.server 8000` still works if you don't mind the noise.

Opening `index.html` directly with `file://` also works, but the "hide Paper button
if the PDF is missing" check only runs over `http(s)://`.

## Deploy to GitHub Pages

1. Push this folder to a repo (contents at the repo root, or in `/docs`).
2. Settings → Pages → deploy from branch → `main` → `/ (root)` (or `/docs`).
3. The included `.nojekyll` file keeps Pages from reprocessing the site.

## Add your media (auto-replaces the placeholders)

Every image/video slot shows a clean labeled placeholder until the real file exists,
then swaps in automatically. Just drop files at these exact paths:

| Slot on the page              | Put the file here                          | Paper figure it maps to |
|-------------------------------|--------------------------------------------|-------------------------|
| Hero video (top of page)      | `assets/videos/overview.mp4`  ✅ added     | narrated overview video |
| Social/OG preview image       | `assets/images/teaser.png`                 | `first_image_nanobanana.png` |
| System diagram                | `assets/images/system-diagram.png`         | `GHOSTv2 … Page-4.drawio.png` |
| Depth completion before/after | `assets/images/results/depth-sparse.jpg`, `depth-completed.jpg` ✅ added | `sparse_pcd.png` + `completed_pcd.png` |
| Task 1 … Task 9               | `assets/images/tasks/1_final.jpg … 9_final.jpg`  ✅ added | `task_initial_end_imgs/N_final.jpg` |
| Novice results chart          | `assets/images/results/novice-results.svg` ✅ added | `new_user_task_times_and_rates` (Fig. 6) |
| Expert times chart            | `assets/images/results/expert-times.svg` ✅ added | `expert_time` (Fig. 8) |
| (optional) Tablet interface   | `assets/images/tablet-interface.png`       | `tablet_interface_gemini.png` |
| (optional) RGB-only ablation  | `assets/images/rgb-only.png`               | `GHOST-RGB-Only2.png`   |
| Paper PDF                     | `assets/pdf/paper.pdf`                      | the manuscript          |

Notes:
- The result charts are the SVGs from the arXiv HTML version, with the empty bottom margin trimmed from the viewBox.
- Task images are already wired to your `N_final.jpg` files with the correct
  (paper) mapping — display 3↔file 4, display 4↔file 3, display 8↔file 5, and files
  6/7/8 → displays 5/6/7. Verified visually, so no renaming needed.

## Setup instructions

The **Setup** section (`#setup` in `index.html`) links the three repos: `h2r/GHOST`
(Unity client), `h2r/spot_ros2_multi_ws` (ROS 2 server) and `h2r/SpotObserver`
(perception). Keep it in sync with the top-level `README.md` when the setup changes.

## Structure

```
index.html          all content/sections
css/style.css        styles (light/dark, responsive)
js/main.js           placeholders, copy buttons, nav highlight
assets/
  images/            figures + teaser-poster.svg
  images/tasks/      task1..task9
  videos/            teaser.mp4, overview.mp4
  pdf/               paper.pdf
```
