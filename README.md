# Burrow

A bite-sized learning app for any topic. Lessons run down a tunnel through layers of earth, guided by a mole in a yellow helmet.

- **Path:** short lessons with quizzes, matching, ordering, fill-the-gap and explain-it-in-your-own-words questions
- **Decode:** paste a confusing post or add a screenshot, get the jargon explained, and turn it into lessons
- **Topics:** type any subject and get a course
- **Review:** spaced repetition, plus a searchable jargon bank
- **Quick dig:** 60 seconds, as many right as you can
- **Rewards:** XP, levels, daily quests with a chest, and a streak that forgives one missed day a week
- **Sound:** effects made in the browser, with a mute button

## Running it

Everything is in `index.html`. There is no build step: open the file in a browser, or serve the folder with any static host such as GitHub Pages.

## What works where

Burrow was built as a Claude artifact, and Claude writes and marks the new material.

| | In Claude | On its own |
|---|---|---|
| All 18 built-in lessons, review, streak and XP | Yes | Yes |
| Explain-it-yourself answers | Marked by Claude | You mark yourself against a model answer |
| New topics, Decode, follow-up questions, replacement questions | Yes | No |
| Progress | Saved to your Claude account | Saved in that browser only |

Progress does not sync, but you can move it: use **Back up or move your progress** at the bottom of the Review tab. Restoring merges with what is already there and never deletes anything. Topics made in Claude can be moved this way too, including the lessons already written.

## Installing it on a phone

Open the GitHub Pages site in Chrome, then use the menu and choose **Add to Home screen**. It works offline after the first visit.
