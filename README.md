# Keyflow — Typing Speed Test

A responsive, browser-based typing practice tool built with semantic HTML, CSS and vanilla JavaScript. No build step, package manager, account or backend is required.

## Features

- 15, 30 and 60-second sessions.
- Three passage levels: everyday, thoughtful and technical.
- Live words per minute, accuracy, error count and progress.
- Character-by-character correct/incorrect feedback.
- Automatic completion when the timer expires or the passage is finished.
- Personal best WPM stored locally in the browser.
- Responsive layout and keyboard-accessible controls.
- Reduced-motion support and no runtime framework dependencies.

## Run locally

```bash
git clone https://github.com/harshit2k9/TypingSpeedTest.git
cd TypingSpeedTest
python -m http.server 8000
```

Open http://localhost:8000.

## Scoring

WPM is calculated from correctly typed characters divided by five, normalized to one minute. Accuracy is the percentage of typed characters matching the passage at their exact positions. Errors count mismatched characters. The personal best is stored in localStorage on the current browser.

## Deploy to GitHub Pages

The included GitHub Actions workflow publishes the repository root on every push to `main`. In repository Settings → Pages, select **GitHub Actions** as the build and deployment source.

## Project structure

- `index.html` — accessible application structure.
- `style.css` — responsive design system.
- `script.js` — passages, timer, scoring and local best.

## Privacy

No account or server is used. Typing input remains in the browser and is not transmitted. Personal best is stored locally.

## License

No license is declared.
