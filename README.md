# Keyflow — Typing Speed Test

A responsive browser-based typing practice tool built with semantic HTML, CSS and vanilla JavaScript. No build step, package manager, account or backend is required.

## Features

- 15-, 30- and 60-second sessions.
- Three passage levels: everyday, thoughtful and technical.
- Live words per minute, accuracy, error count and progress.
- Character-by-character correct/incorrect feedback.
- Automatic completion when the timer expires or the passage is finished.
- Personal best WPM stored locally in the browser.
- Responsive layout, keyboard-accessible controls and reduced-motion support.

## Run locally

```bash
git clone https://github.com/harshit2k9/Keyflow-Typing-Test.git
cd Keyflow-Typing-Test
python -m http.server 8000
```

Open http://localhost:8000.

## Scoring and privacy

WPM is calculated from correctly typed characters divided by five, normalized to one minute. Accuracy is the percentage of typed characters matching the passage at their exact positions. Typing input remains in the browser; the personal best is stored in localStorage and is not transmitted to a server.

## Deployment

The included GitHub Actions workflow publishes the repository root to GitHub Pages on pushes to `main`. Set the repository Pages source to **GitHub Actions**.

## Project structure

- `index.html` — accessible application structure.
- `style.css` — responsive design system.
- `script.js` — passages, timer, scoring and local best.

No repository license is currently declared.
