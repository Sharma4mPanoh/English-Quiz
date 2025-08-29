# English Quiz

This project is a simple **English Quiz Game** built as a single-page HTML application. It is designed to be run directly in a browser (no external server required). The quiz is styled with a black background and uses white cards for questions, controls, and notes.

---

## 🎮 Features
- **Three Levels**: Beginner, Intermediate, and Expert (selectable via pill buttons).
- **Question Format**: Each question is displayed in a white box with **4 choices**, only one correct.
- **Controls**:
  - **Start**: Starts the quiz at the selected level.
  - **Pause / Resume**: Temporarily freezes gameplay.
  - **Stop**: Resets the game to initial state.
- **Score Tracker**: Displays your score and current question progress.
- **Feedback**: Instant feedback after submission (correct/incorrect answer).
- **Keyboard Shortcuts**:
  - `S`: Start game
  - `P`: Pause/Resume
  - `X`: Stop
  - `1-4`: Select answer options
  - `Enter`: Submit or move to next question
  - `N`: Next question

---

## 🚀 How to Run
1. Clone or download this repository.
2. Open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari).
3. Choose a difficulty level, press **Start**, and begin the quiz.

---

## 📂 Project Structure
```
english-quiz/
│
├── index.html   # Main quiz application (single file)
└── README.md    # Documentation
```

---

## 🛠️ Customization
- **Questions** are stored inside the JavaScript object `QUESTIONS` in `index.html`. You can add or edit questions per level.
- **Styling** can be modified inside the `<style>` block (colors, fonts, layout).

---

## 🌐 Hosting
You can host this quiz on **GitHub Pages**:
1. Push the repository to GitHub.
2. Go to **Settings → Pages**.
3. Set the branch to `main` (or `master`) and select `/root`.
4. Access your quiz at: `https://<username>.github.io/<repository-name>`

---

## 📜 License
This project is open-source and free to use for educatio