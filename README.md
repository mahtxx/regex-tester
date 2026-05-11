# Regex Tester

A live regular expression tester with real-time match highlighting, flag toggles, and a match details panel.

🔗 **[Live Demo](https://mahtxx.github.io/regex-tester/)**

## Features

- 🔍 Live match highlighting as you type
- 🚩 Toggle flags: `g` (global), `i` (case insensitive), `m` (multiline), `s` (dotAll)
- 📋 Match list with index number and character position
- ✅ Valid/Invalid regex indicator
- 🎨 Highlighted overlay on the test string

## How to Customize

### Change the default pattern and test string
At the bottom of the script:
```js
patternInput.value = '\\b[A-Z][a-z]+\\b'; // your default pattern
testInput.value = 'Your default test string here';
run();
```

### Change highlight color
In the CSS:
```css
mark.m {
  background: rgba(251, 191, 36, .3);  /* yellow highlight */
  outline: 2px solid rgba(251, 191, 36, .6);
}
```

### Add more flags
Add a new button in the HTML:
```html
<button class="flag-btn" data-flag="u">u</button>
```

## Tech Stack
- Vanilla HTML/CSS/JS
- Uses native `RegExp` — no external libraries
