# NPTEL Studyroom

**A focused, self-contained study platform for NPTEL learners.**

[View Live Demo](https://umesh4ever.github.io/learning_nptel/#/)

NPTEL Studyroom turns weekly course questions and assignment banks into a practical exam-preparation experience. It combines timed tests, difficulty-based practice, learning mode, explanations, study notes, saved progress, and offline access in one responsive web app.

## Why I built it

Preparing for NPTEL courses should not require switching between PDFs, scattered notes, and separate quiz websites. I built this project to create a faster, organized, and more consistent study workflow.

The app lets a learner choose a course, select specific weeks, configure a test, attempt it under a timer, review every answer, and resume where they left off. Study content remains available without an account or backend.

## Key features

### Multiple study formats

- **Assignment tests** for official week-wise question banks
- **Practice quizzes** with Easy, Medium/Hard, and Mixed difficulty modes
- **Learning mode** that reveals an answer and its explanation immediately
- **Week-by-week notes** generated from course topics and explanations
- **Year and session filters** for assignment courses where that data is available

### Flexible test setup

- Select one or more weeks
- Choose a difficulty and question count
- Set a timer from 5 minutes to 3 hours
- Start a complete-paper test in one action
- Balance mixed questions evenly across selected weeks

### A useful results experience

- Score, attempted, unanswered, correct, and incorrect summaries
- Immediate feedback after submission
- Review of selected answers and correct answers
- Explanations for every reviewable question
- Clear handling of unanswered questions and timed-out tests

### Reliable local experience

- Setup choices and active tests are saved in the browser
- Reloading restores the current question and selected answers
- The original deadline continues running after a reload
- Answers and progress are kept locally, without an account
- A production service worker caches the app shell for offline reopening
- Desktop and mobile layouts use responsive, accessible controls

## Courses included

- Conservation Geography assignments
- Industry 4.0 and Industrial IoT assignments
- Industry 4.0 and Industrial IoT practice questions
- Introduction to the Internet of Things practice questions

Each course loads its own question data dynamically, keeping the experience organized and avoiding unnecessary data downloads.

## What I developed

This project was designed and implemented as a complete frontend application, including:

- A multi-course React interface with hash-based routing
- Dynamic, normalized JSON loaders for different course and assignment formats
- Reusable test-generation logic with difficulty and week balancing
- Local state persistence and robust quiz restoration
- Deadline-based timers that continue correctly across page reloads
- Practice and learning quiz behavior
- Detailed results and answer-review screens
- Week-based study notes
- Static-site deployment support for GitHub Pages
- A service worker for cached app assets and offline reopening

The implementation prioritizes predictable behavior: test questions are validated before starting, saved state is checked before restoration, and unavailable or malformed saved quizzes are handled with clear recovery feedback.

## Tech stack

- **React 19**
- **React Router 7**
- **Vite 8**
- **Tailwind CSS 4**
- **JavaScript / ES modules**
- **Browser Local Storage**
- **Service Worker / Web App caching**
- **GitHub Pages**

## Getting started

### Prerequisites

- Node.js
- npm

### Run locally

```bash
npm install
npm run dev
```

Open the local address printed by Vite.

### Production build

```bash
npm run build
npm run preview
```

### Lint

```bash
npm run lint
```

## Project structure

```text
src/
├── app/
│   ├── routes/          # Course, setup, notes, and error routes
│   └── router.jsx       # Application route configuration
├── components/          # Shared navigation, layout, icons, and UI
├── data/
│   ├── courseData.js    # Course catalog, loaders, and test generation
│   ├── assignments/     # Week-wise assignment question banks
│   └── notes_based/     # Practice questions and study content
├── features/
│   ├── quiz/            # Quiz, timer, and results experiences
│   ├── setup/           # Week selection and test configuration
│   └── studyroom/       # Shared state and browser persistence
├── App.jsx
└── main.jsx

public/
└── sw.js                # Offline app-shell caching
```

## Deployment

The project is a static client-side application, so it can be hosted without a server or API key.

It is configured with a GitHub Pages base path and hash-based routing, making it suitable for repository subpath hosting. For a GitHub Pages deployment:

1. Build the project with `npm run build`.
2. Publish the generated `dist` folder.
3. Enable GitHub Pages for the repository.
4. Replace `YOUR_HOSTED_LINK_HERE` above with the final URL.

The existing npm scripts also support deployment with:

```bash
npm run deploy
```

Service-worker features require HTTPS, or `localhost` for local development.

## Engineering highlights

- Normalizes different question formats into one consistent model
- Dynamically imports course data only when that course is opened
- Divides test questions across selected weeks while respecting available content
- Restores active quizzes against their original start and deadline times
- Keeps the app usable after interruptions through resilient local persistence
- Uses route-based lazy loading to reduce the initial JavaScript payload
- Separates routing, shared state, course data, setup flows, and quiz features

## Future improvements

- Add more NPTEL courses and richer course metadata
- Add searchable questions and topics
- Add analytics for progress across weeks
- Export or print review sheets
- Add automated tests for test generation and state restoration
- Expand service-worker caching for more offline scenarios

## Author

Built by [Umesh](https://github.com/umesh4ever) — focused on building clear, practical, and reliable web experiences.
