# Quiz CLI

An interactive command-line quiz game for learning JavaScript, Node.js, and general programming concepts.

## Overview

Quiz CLI is a dependency-free Node.js terminal application. Players choose a topic and question count, answer shuffled multiple-choice questions, receive immediate feedback and explanations, and review incorrect answers at the end.

## Features

- Three question categories: JavaScript Basics, Node.js Fundamentals, and General Programming.
- Interactive numeric menus and a replay prompt.
- Shuffled questions, progress display, scoring, explanations, and incorrect-answer review.
- Terminal colors implemented with ANSI escape codes and Node.js built-in modules.

## Technology Stack

- JavaScript using native ES modules.
- Node.js 18 or newer.
- Node.js built-in `readline`, `node:fs/promises`, `node:path`, and `node:url` APIs.
- Quiz content stored in `data/questions.json`.
- No third-party runtime dependencies are declared in `package.json`.

## Architecture

`index.js` loads the JSON question bank, drives category and question-count selection, and coordinates the application loop. `src/input.js` wraps Node's `readline` interface with asynchronous prompt, selection, confirmation, and pause helpers. `src/quiz.js` implements question shuffling, quiz state, answer evaluation, progress, and results. `src/colors.js` provides ANSI styling helpers. Question content is maintained separately in `data/questions.json`.

## Project Structure

```text
.
├── data/
│   └── questions.json  # Categories, questions, answer indices, explanations
├── src/
│   ├── colors.js       # ANSI terminal color helpers
│   ├── input.js        # Interactive terminal input helpers
│   └── quiz.js         # Quiz state and game logic
├── index.js            # Application entry point and main loop
├── package.json        # Project metadata, scripts, and Node.js requirement
└── .gitignore
```

## Prerequisites

- Node.js 18.0.0 or newer.
- A terminal that supports interactive standard input/output. ANSI color support is used for styling.

## Installation and Setup

```bash
git clone https://github.com/lion9/test-app.git
cd test-app
```

There are no external packages to install. If you want to use npm scripts, npm is distributed with Node.js.

## Usage

Start the quiz from the repository root:

```bash
npm start
```

Alternatively, run the entry point directly:

```bash
node index.js
```

Choose a category and the available question count by entering the corresponding menu number. Answer each multiple-choice question with its displayed number, press Enter to continue between questions, and choose `y` or `n` when asked whether to play again. Each category currently contains five questions; the count menu offers all questions and the applicable 3- or 5-question options. Question order is shuffled for each quiz.

## Configuration and Question Data

No environment variables or external services are required. The `.env` file is ignored by Git but is not read by the application.

Edit `data/questions.json` to change the question bank. It contains categories keyed by identifier; each category has a display `name` and a `questions` array. Each question object uses:

- `question`: the prompt text.
- `options`: answer choices in display order.
- `answer`: zero-based index of the correct option in `options`.
- `explanation`: optional feedback shown after the answer.

Ensure each `answer` index points to a valid option. The current selection logic supports categories with at least one question; 3- and 5-question choices are shown only when the category has enough questions.

## Testing

Run the configured test command with:

```bash
npm test
```

The script invokes Node's built-in test runner (`node --test`). No test files are present in the repository at the time this README was prepared, so the command does not currently exercise project-specific automated tests.

## Build and Deployment

No build step, bundler, or deployment configuration is present. Run the application directly with Node.js in an interactive terminal.

## API

This is a local command-line application and does not expose an HTTP or other network API.

## Contributing

No project-specific contribution guide was found. For changes, keep question data in the existing JSON format, use the existing native ES-module structure, and run `npm test` before submitting a pull request.

## License

`package.json` declares the project license as MIT. A separate `LICENSE` file was not present in the repository listing; consult the project owner for the authoritative license text.
