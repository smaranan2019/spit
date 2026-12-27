# Spit

The party game where you spit out an answer before anyone else does.

An online remake of the game splat, built to bring family and friends together with a roaring fun time!

**Play it:** https://smaranan2019.github.io/spit/

## How to play

1. Read the question.
2. First to shout an answer the judge approves scores the point.

For example, the card "Job that ends…" flips to "**with a T**", and someone shouts "Dentist!"

## Features

- 300 cards: 100 each in Easy, Medium and Hard
- Tap to flip a card, swipe left for the next one and swipe right to go back
- Continue where you left off on the same device
- Works on phones, tablets and computers

## How it's built

One `index.html` file with plain HTML, CSS and JavaScript. It has no framework, build step, server or database. The only outside resource is a font from Google Fonts.

Progress is saved in the browser's `localStorage`, so it stays on that device and browser.

## Add or change questions

Open `index.html` and find `const DECK`. Each line is one card:

```
Category|rule
Job|ends with T
```

The rule's first word shows on the front of the card and the rest shows in bold on the back. Each level can hold any number of cards, but don't use the same line twice in one level.

If you change how many cards a level has, players' saved progress starts again.

## Security

- The questions are part of the page and players have no way to submit anything, so they can't change the cards for each other.
- Someone can edit the page in their own browser, but only they see it, and it goes away when they reload.
- Changing the game for everyone needs write access to this repository. Keep two-factor authentication on for the GitHub account, and only add collaborators you trust.
