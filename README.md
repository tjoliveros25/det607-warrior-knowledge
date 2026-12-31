# Warrior Knowledge flight plan

A six-week study path for Warrior Knowledge, built for AFROTC Detachment 607 cadets and open to anyone who wants to learn it.

![The Warrior Knowledge flight plan home screen](docs/preview.jpg)

Each week opens when you pass the week before it, and each week practices in a different way:

| Week | Topic | Main practice style |
| --- | --- | --- |
| 1 | Foundations: basic responses, core values, honor code, Airman's Creed verse 1 | Flashcards and recite |
| 2 | Mission statements, Creed verse 2 | Matching |
| 3 | Rank structure and insignia, Creed verse 3 | Putting in order and picture questions |
| 4 | Commands and bases, Creed verse 4 | Typing from memory |
| 5 | Chain of command | Listening and picture questions |
| 6 | Code of Conduct and the full Creed | Reciting line by line, then a final |

Each week has its own color scheme, styled after the Det 607 display board. Weeks 1 to 5 need 80% on the checkpoint to open the next week. The week 6 final needs 90%. Practice modes are grouped into Learn, Quiz, Recall and Challenge. Study works like Quizlet: Learn is adaptive (multiple choice first, then typing; anything you miss comes back in the same round until it is mastered), flashcards sort into Still learning and Know it, and Recite opens with an overview of the whole passage, highlights the exact words you missed, brings missed lines back, and ends with a list of words to focus on. Every week also has build-the-line (tap the words of a line in order), a Review misses deck that holds every missed question until you get it right, fill-the-blank, true-or-false and a 60-second sprint. A practice test (30 mixed questions with picture questions, scored by topic) is always open and never changes week progress. Picture questions use the official insignia charts from the Det 607 Warrior Knowledge Guide (Air Force officer and enlisted, Space Force enlisted, and AFROTC POC cadet ranks), saved in `insignia/`. A Name them all mode asks for whole lists, such as the 7 basic responses, the 9 MAJCOMs or all 6 articles of the Code of Conduct. The Week tab shows a red ! until that week's checkpoint is passed and a green check after; the Practice test tab gets a check once you score 80% or more. The Timeline tab lays out Air Force, Space Force and AFROTC history by decade and date (including both service birthdays), with filters and five games: put in order, what year, what happened, date flashcards and Who am I. The Study guide tab puts every fact from all six weeks on one searchable page that prints cleanly. There is also a reference library with missions and visions (AETC, Air University, AFAC and more), Air Force history, leadership styles, Tuckman's team stages, Comprehensive Airman Fitness, drill basics and links to the source publications.

The site has six tabs (Home, Week, Study guide, Timeline, Practice test, Library) in a header that tucks away while you scroll down and comes back when you scroll up or move the cursor to the top edge. Keyboard shortcuts make practice quick: Space flips a flashcard, arrow keys move between cards, 1 to 4 picks an answer, T or F answers true-or-false, Enter goes to the next question, Shift + 1 to 6 switches tabs, / searches the study guide, and ? shows the full list. On a phone, swipe flashcards left or right.

A formation flyby crosses the home screen, a jet marks your current week, passing a checkpoint or the practice test sets off a celebration, and a day streak tracks practice days. Motion turns off for anyone whose device asks for reduced motion.

Progress is saved in the browser on the device you use. Nothing is sent anywhere.

## Run it

It is one page with no build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Put it online with Vercel

1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Leave the framework preset as **Other**, with no build command and no output directory, then choose **Deploy**.

`vercel.json` adds basic security headers and caches the fonts. Each push to the main branch updates the site.

## Keep it current

Names in the chain of command change. They are in `index.html`: search for `Chain of command` and update the names to match the current Warrior Knowledge Guide, then replace that leader's portrait in `photos/leaders/`. The Air Force and Space Force songs are not included: practice them from the official guide. The library has a tracker to check off verses 1 to 4 of the Air Force Song and the Space Force Song.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site: layout, styles, questions and study logic |
| `crest.png`, `favicon.png`, `apple-touch-icon.png` | The Det 607 crest at three sizes |
| `fonts/` | Barlow Condensed, Inter and Rajdhani, bundled so the site works without outside font services (SIL Open Font License, see `fonts/OFL.txt`) |
| `insignia/` | Rank insignia cut from the official charts in the Warrior Knowledge Guide |
| `photos/leaders/` | Official portraits for the chain-of-command cards and photo questions. Replace a file when a leader changes |
| `docs/preview.jpg` | The picture at the top of this README |
| `vercel.json` | Vercel settings |

## Disclaimer

A cadet-made study aid. It is not an official U.S. Air Force, U.S. Space Force or AFROTC website, and it is not endorsed by them.

## Contact

Cadet Tristan Oliveros, Fall 2026 GMC Advisor, AFROTC Det 607: tristan.oliveros.dev@gmail.com

## License

Code is under the MIT License (see `LICENSE`). Quoted Air Force and Space Force material is a U.S. government work.
