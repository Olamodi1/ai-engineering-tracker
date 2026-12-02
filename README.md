# AI Engineering Tracker

A personal progress dashboard for [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch): 20 phases, 542 lessons.

**Live site:** https://olamodi1.github.io/ai-engineering-tracker/

## What it does

- Tick off lessons as you finish them, phase by phase
- Overall progress, hours of lessons completed, daily streak and lessons this week
- "Up next" card that links straight to the next lesson and its code
- Activity heatmap for the last 20 weeks
- Light and dark mode, works on phone

## Where progress is saved

Progress lives in your browser (localStorage), so nothing is uploaded anywhere. To move it to another device or browser, click **Backup** to download a JSON file, then **Restore** on the other device.

## Updating the lesson list

The curriculum is embedded in `index.html`. It was taken from the course repo on Dec 2, 2026. If the course adds lessons, the list can be regenerated from the course's `phases/` folder.
