# Ask or Guess? I Turned a 2026 Lesson Into a Game

A short browser game where you play the AI pair programmer. You get six tickets, and for each one you decide: **ask a question** or **start coding**.

Asking isn't always right. Some tickets are clear enough to build straight away.

**[Play the game](https://elsie-rainee.github.io/ask-or-guess/)**

## Why I made it

In 2026 I spent a month pair programming with Cursor, GitHub Copilot and Claude Code, and [wrote about it](https://dev.to/elsie-rainee/i-tried-pair-programming-with-three-different-ai-tools-for-a-month-2nnc).

In the comments, [RoutineKit](https://dev.to/routinekit) pointed out how differently tools behave when they're unsure: some ask, others fill the gap and keep going. That matched my experience, so I turned it into something you can play.

## How to play

1. Read the ticket.
2. Choose **Ask a question** or **Start coding**.
3. See why your call was good or risky.
4. Open the related post if you want the full story.
5. After six tickets, check your results.

The results count two kinds of mistakes: risky guesses and unneeded questions.

## What the tickets cover

- Matching payments across dates and time zones
- Duplicate customers in a Shopify and Salesforce sync
- Limits and failures in an AI feature
- Writing tests from expected behavior
- Small, clearly defined changes that need no questions

The tickets are simplified examples, not real client work.

## Built with

- HTML, CSS and JavaScript in a single file
- Google Fonts
- GitHub Pages for hosting
- No build step

## Run it locally

```bash
git clone https://github.com/elsie-rainee/ask-or-guess.git
cd ask-or-guess
```

Then open `index.html` in your browser.

## Add your own ticket

Add an object to the `t` array in `index.html`:

```js
{
  q: "Add a discount field to checkout.",
  clear: false,
  why: "Ask how the discount is calculated and when it applies.",
  link: pair
}
```

Set `clear` to `true` if the ticket has enough detail to start coding.

## What I'm taking into 2027

Ask before inventing. State the goal, the limits and what "done" looks like before writing code.

## Credits

Idea sparked by a comment from [RoutineKit](https://dev.to/routinekit). Built with help from an AI assistant for the [DEV New Year Challenge](https://dev.to/challenges/new-year-2026-12-30).
