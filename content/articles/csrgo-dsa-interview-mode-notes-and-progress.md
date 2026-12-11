---
title: "Practise Like It Is Real: Interview Mode, Notes and Progress on CSRGO DSA"
seoTitle: "CSRGO DSA Interview Mode, Notes and Progress Tracking"
description: "How to use CSRGO DSA's mock interviews, personal notebook, PDF export and profile dashboard to turn practice into interview-ready skill, privately."
date: 2026-12-11
weight: 3
area: "dsa"
category: "Platform Guide"
thumbnail: "/images/articles/csrgo-dsa-interview-mode-notes-and-progress.svg"
icon: "timer"
author: "Srikanth"
---

Solving problems at your own pace and solving them in an interview are different skills. At home you can pause, look something up, or come back tomorrow. In an interview you have one unfamiliar problem, a clock, and someone waiting for you to explain your thinking.

[CSRGO DSA](https://dsa.csrgo.com/) has three features built to close that gap: **Interview Mode** for realistic practice, **Notes** for capturing what you learn, and the **Profile** dashboard for seeing your progress honestly. This article explains how to use each one and how they fit together.

## Interview Mode

The [Interview page](https://dsa.csrgo.com/interview/) offers two ways to start a mock session.

### Quick Interview

One problem, 30 minutes, any difficulty. You press start and you are given a problem you did not choose. This is the closest thing to the surprise of a real interview, and it is ideal as a short daily habit.

### Custom Session

The custom session lets you configure every part of the session:

- **Number of problems**: one for a phone-screen style round, or two or three for a longer onsite round.
- **Time limit** in minutes.
- **Difficulty**: any, Easy, Medium or Hard.
- **Path**: restrict problems to Basic, Advanced or Mastery.
- **Topic**: practise one weak area under pressure.
- **Company**: draw problems reported in interviews at a particular company.

The site checks how many problems match your filters before you start, so you will not begin a session that cannot be filled.

### How to run a useful mock

A mock interview only helps if you treat it like a real one:

1. **Close other tabs.** The session view is distraction-free by design, so do not undo that.
2. **Talk out loud.** Explain your understanding of the problem, the brute-force idea, and why you are choosing a better approach. It feels strange alone, but it is the skill interviewers actually grade.
3. **State the complexity** of your solution before you say you are done.
4. **Stop when the timer stops.** Running over teaches you nothing about pacing.

### Past Interviews

Every session is saved to **History**. You can review how long each problem took, whether you solved it, and return to the problems themselves. Over a few weeks, the history shows trends that are hard to notice day to day. You might be fast on arrays but consistently slow on trees, or your Medium solve rate might have doubled since last month.

## Notes: your personal notebook

There are two kinds of note on CSRGO DSA.

**Problem notes** are written on each problem page under *Personal Notes*. They support Markdown, so you can include a short code fragment or a bullet list. A useful note answers three questions:

- What was the key idea?
- What mistake did I make first?
- What other problem does this remind me of?

**Reflections** are written after an interview session. They cover the session as a whole: what went well, where you froze, and what to practise next.

Both appear on the [Notes page](https://dsa.csrgo.com/notes/), which you can search and filter by difficulty. That page turns scattered thoughts into a revision resource you can read through in an evening before an interview.

### Exporting notes as a PDF

The **Download PDF** option builds a document from your notes. You choose what to include:

- problem notes, reflections, or both;
- optionally, extra data for each problem: the statement, the time and space complexity, examples, constraints and real-world uses.

With everything enabled, the result is a personalised revision book made of the problems you solved, explained in your own words. It is also easy to print or read offline on the way to an interview.

## Profile: your progress at a glance

The [Profile page](https://dsa.csrgo.com/profile/) is described as your personal command center. It brings everything together:

- **Problems**: solved, saved and marked-for-revision counts, with an overall completion percentage.
- **Learning Paths**: completion for Basic, Advanced and Mastery.
- **Interviews**: number of sessions, total time practised, and solve and attempt rates.
- **My Notes**: total notes, split between problems and interviews, with an export shortcut.

Treat these numbers as signals, not scores. A high *solved* count paired with a large *revise* list means you are moving fast but not retaining much, so slow down. A low interview solve rate alongside strong path progress means you know the material but need more practice under time pressure.

## Your data stays on your device

Everything above is stored in your browser's local storage. There is no login and no server copy of your notes or history. That is good for privacy, but it means you are responsible for backups.

Under **Data Sync** on the Profile page:

- **Export** downloads all of your progress, notes and history as a JSON file.
- **Import** restores from such a file, for example on a new laptop or a different browser.

Export after any week in which you wrote notes you would hate to lose. The **Account** section also lets you change your display name or reset everything if you want a fresh start.

## Putting it together: a weekly loop

1. Solve new problems from your [learning path](/articles/csrgo-dsa-learning-paths-explained/), writing a short note for each.
2. Twice a week, run a **Quick Interview**.
3. Once a week, run a **Custom Session** on your weakest topic, then write a reflection.
4. On the weekend, read the Notes page and re-solve everything flagged *Revise*.
5. Check the Profile page, adjust next week's focus, and export a backup.

This loop is the practical form of the advice in our [8-week interview plan](/articles/java-dsa-interview-preparation-plan/) and the [coding interview patterns](/articles/coding-interview-patterns/) article.

## Summary

Interview Mode trains you to solve under pressure, Notes captures what you learn in your own words, and the Profile page keeps you honest about progress. All three run privately in your browser. Make backups a habit, and use the history and reflections to decide what to practise next.

[Start a Quick Interview on CSRGO DSA](https://dsa.csrgo.com/interview/).
