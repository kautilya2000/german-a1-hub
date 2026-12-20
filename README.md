# Deutsch A1 Hub

An interactive app for learning German at CEFR level A1. It runs entirely in the browser as a single HTML file, with no build step, no backend and no sign-up.

**Try it:** [kautilya2000.github.io/german-a1-hub](https://kautilya2000.github.io/german-a1-hub/), or download `index.html` and open it in any modern browser.

## What's inside

- **12 chapters of exercises** covering the A1 basics, plus a mixed review quiz.
- **Alphabet and spelling:** the trickiest letters, a name speller and a spelling game ("Buchstabieren").
- **Numbers, prices and maths:** 0 to 20 and the tens, a number visualiser, "which number do you hear?", saying prices and doing sums in German.
- **Time and dates:** "Wie spät ist es?", informal time at a glance, saying the date and "Wann ist das?".
- **Sentence builder:** put the words in the right order.
- **Vocabulary games:** match German and English pairs, and "der, die or das?" against a 60-second clock.
- **Pronunciation coach:** every word and sentence can be read aloud. The app picks the clearest German voice available, and you can choose another.
- **Progress saved on your device** in the browser's local storage, including high scores.

## How it's built

- One self-contained `index.html`: plain HTML, CSS and JavaScript, with no framework or dependencies.
- Speech uses the browser's built-in Web Speech API (`speechSynthesis`), so it works offline once the page is loaded.
- Hosted on GitHub Pages straight from the `main` branch.

## License

[MIT](LICENSE)
