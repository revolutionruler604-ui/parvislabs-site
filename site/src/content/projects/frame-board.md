---
title: Frame Board
order: 3
status: Live at home
featured: true
seed: One house.
line: "The family's home operating system. Egloo, the app on each phone, runs the house. The kitchen TV shows it."
links: []
draft: false
---

## The problem

A family runs on a calendar, chores, meals, groceries, notes and timers. A baby adds a log of every feed and diaper, often written at night in a dark room. Each lives in a different app, on one parent's phone. The kitchen TV is in view all day, but nobody taps a TV. The family needs one place for all of it, with almost no effort.

## What it does

Frame Board is the family's home operating system. It keeps one record of the house. Egloo, the phone app, is where the family changes it. The kitchen TV is where everyone sees it.

One tap often does several jobs. Log a diaper, and the day's count goes up on the TV and the stock goes down by one. Log a bottle of breast milk, and the stored milk drops with it. The app marks which milk to use first, and says how many days of diapers are left.

The baby log sits at the top of the app. One tap starts the nursing clock on either side, and the app marks which side is next. Any entry can be added late or fixed afterward. At night the app turns a dim red, so a parent's eyes stay used to the dark. A parent's phone gets an alert when a feed is overdue, a feed runs long, or too few diapers are logged by evening.

The TV reads the whole log. One view shows the last day and the last week. Another sets the week's averages beside the typical ranges published for parents, lays out two weeks of sleep and feeds one row a day, and follows the longest stretch of each night. Sleep nobody logged is estimated from the quiet gaps between entries, and drawn apart from the sleep that was logged.

Dinner starts from the food already in the house. Type in what is in the fridge and freezer, and the app plans the week: fridge food first, then the freezer at a steady pace. Move any dish to another meal and the rest of the plan adjusts. The night before, an alert says what to defrost.

Tasks belong to one parent or both. Pick a task, and the app offers open times that fit around one calendar or both, and the baby's next feed. Chores still open in the evening get one reminder.

The house runs from the same app. Set the thermostat and its day and night schedule, run a sprinkler zone, or pause the watering for rain. Put a recipe on the TV and turn its pages with the remote. For the monthly money talk, the TV shows the household's plan from [Rich Life](/work/rich-life/), one screen at a time.

Each parent can also connect an AI assistant. It reads the house's record, logs a baby entry when its own person asks, and leaves notes for the other parent's assistant.

During the day the TV shows a board that looks like paper: today and the weather, the baby's day, meals, the next few days, to-dos, chores, notes and the egg count. At night it shows the last feed in dim amber. It can also show art: a public-domain painting picked for the season, and collages of family photos made fresh each week. A privacy switch hides calendar and to-do titles and people's names on the board when guests come over. The phone shows who changed what, and a mistaken tap can be undone.

A small computer in the house keeps the record, draws each board as a 4K picture, sends it to the TV and deletes the one before.

## How it was built

Builder agents write the code, each in its own copy, on invented sample data. Three board designs were built and judged side by side, and the winner, a broadsheet layout on bone-colored paper, is the one on the TV. Every change ends with a final check: more than 2,900 tests as of December 24, 2026, plus a sweep that fails if the house's names, calendar links or keys turn up in the code. The tests stand in for each network call, so they never reach the internet.

## What we learned

- A screen nobody taps goes stale unless changing it takes one tap somewhere else. So the phone came first, and the TV follows it.
- A program started by a signed-in user could not reach the TV. One that starts with the computer itself could, so the board runs that way and restarts on its own when the code changes.
- A guess shown as a fact misleads. Estimated sleep is drawn hollow and says "about", and the published ranges are shown as ranges, never as targets.
