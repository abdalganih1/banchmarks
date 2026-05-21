# Benchmark #9 — Educational Quiz Game

## Category: Pure Frontend (HTML/CSS/JS)
## Difficulty: Easy
## No API Required

## Description
Interactive quiz game with timer, animations, and score tracking.

## Requirements

### Questions
- 10 multiple-choice questions stored as JSON
- Questions shuffled randomly each session
- 4 answer options per question

### Timer
- 30-second countdown per question with progress bar
- Timer STOPS when answer is selected
- Auto-advance when timer expires (counts as wrong)

### Transitions
- CSS slide animation between questions
- Smooth, not jarring

### Answer Feedback
- Correct answer: green highlight
- Wrong answer: red highlight + show correct answer in green
- Brief delay before advancing to next question

### Results Page
- Percentage score
- Encouraging message based on score tier
- Full review of all questions showing: user's answer vs correct answer
- Ability to restart

### Confetti
- Confetti animation on success (>70%)
- Use `canvas-confetti` CDN or pure CSS particles
- Should not require heavy library

### High Score
- Best score saved in localStorage
- Displayed on start screen

## Technical Stack
- HTML / CSS / JS only
- `canvas-confetti` from CDN (optional, CSS alternative acceptable)
- Questions as inline JSON or separate `.json` file

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 40% | Timer works, scoring correct, review shows answers |
| Code Quality | 20% | State machine clean, no global state mess |
| UI/Design | 15% | Animations smooth, feedback clear |
| Completeness | 15% | Confetti, high score, shuffle, all features |
| Edge Cases | 10% | Timer stops on answer, timer expiry handled |

## Key Differentiators
- Does the timer stop when answer is selected?
- Does the review page show what the user chose vs the correct answer?
- Does confetti work without a heavy library?
