# IELTS Beginner Practice

Interactive English learning app for IELTS preparation — built with vanilla HTML, CSS, and JavaScript (no framework, no build step).

## Features

- **Grammar Quizzes** — 15 questions each for Tenses, Articles, and Prepositions with instant feedback and explanations
- **Vocabulary Flashcards** — 36 words across 3 categories (Academic, Everyday, IELTS Common) with spaced repetition
- **Listening Practice** — 5 IELTS Section 1 conversation scenarios with comprehension questions
- **Reading Passages** — 3 IELTS-style passages with timed reading and multiple-choice questions
- **Weekly Score Tracker** — Progress tracking with estimated IELTS band score
- **Personalized Recommendations** — Study suggestions based on quiz performance

## Getting Started

Simply open `index.html` in a browser, or run a local server:

```bash
# Python 3
python3 -m http.server 8000

# Node.js
npx serve .
```

Then open http://localhost:8000

## Structure

```
.
├── index.html    # Main app page (single-page application)
├── styles.css    # Responsive styling
├── app.js        # Application logic (navigation, quizzes, scoring)
├── data.js       # Quiz content, vocabulary, passages
└── README.md
```

## Deploy

This is a static site — deploy anywhere:
- GitHub Pages
- Vercel
- Netlify

## Data Storage

All progress is saved in the browser's localStorage. No backend required.
