---
layout: essay
type: essay
title: "Learning How Long Coding Really Takes"
date: 2026-12-12
published: true
labels:
  - Software Engineering
  - Project Management
  - Effort Estimation
---

Working on Manoa Bathroom Finder helped me understand why estimating software development time is difficult. A change might look small on the page, but making it work can involve the database, permissions, testing, and debugging. Comparing my estimates with the time I recorded helped me see which parts of the work I had overlooked.

I started keeping an effort estimation log on August 31, 2026. During the final project, our team also recorded effort on the M1, M2, and M3 GitHub project boards. The final spreadsheet brought these records together.

## How I Made My Estimates

I based my estimates on the task requirements, how familiar I was with the code, and my experience with related assignments. I did not use a formal calculation. I thought about what needed to change and whether I understood the tools involved.

My earlier effort log gave me examples of how unfamiliar work affected my time. For Jamba Juice 1, I estimated 35 minutes but recorded 150 minutes. I needed extra time to understand TypeScript classes, constructors, arrays, and methods. For Jamba Juice 2, I estimated 30 minutes and recorded 75 minutes. It was easier than the first assignment, but I still needed time to understand how the classes worked together.

These experiences helped me recognize that learning and checking the code belong in the estimate. However, I did not consistently look up a previous task and use its recorded time to calculate a new estimate. That is something I would improve.

## What Our Project Records Showed

In M2, issue #29, adding Playwright form tests, had an estimate of 90 minutes and a reported actual of 180 minutes. Updating the Navbar in issue #18 had an estimate of 70 minutes and a reported actual of 55 minutes. The testing task required much more time than expected, while the Navbar work finished below its estimate.

In M3, issue #52, allowing users to suggest hours corrections, had an estimate of 60 minutes and a reported actual of 120 minutes. This involved the request fields, database migration, submission handling, and admin approval behavior. It was more than adding two inputs to a form.

Issue #53, adding an admin edit button to restroom detail pages, had an estimate of 60 minutes and a reported actual of 90 minutes. The button also needed to connect to the existing editing workflow, and we checked how the page behaved for admin and signed-out users.

These examples helped me understand that a feature should be estimated as a complete workflow.

## Was Estimating and Tracking Useful?

Estimating gave me a starting point for planning and thinking through an issue before working on it. Even when the number was wrong, comparing it with the final effort helped me identify missing steps.

Tracking showed me that testing and verification could take a significant amount of time. Changes were followed by lint checks, browser testing, build checks, and sometimes more debugging. For example, while working on the hours-correction feature, we also investigated failing Playwright checks involving hidden elements and selectors.

The main benefit was seeing where my time went, especially when testing and debugging took longer than expected. I did not use a formal calculation, but comparing the records helped me understand what I should include in future estimates. I would use these records more directly when estimating similar work in another project.

## How I Tracked Actual Effort

For coding sessions, I checked the clock before starting and after finishing and recorded the elapsed time. Earlier ICS 314 exercises also used timers, so time tracking was part of my process before preparing the final report.

Coding effort included implementation, debugging, testing, and checking changes. Because I used AI during much of this work, the time spent interacting with it was part of the overall work session.

Non-coding effort was harder to separate. I used approximate recollections for planning, documentation, communication, and updating project information. Some missing coding and non-coding breakdowns were reconstructed with AI assistance while preparing the final report. These portions are less precise than time recorded during a session.

When preparing the final spreadsheet, I organized the effort records from M1, M2, and M3 and checked that each issue appeared once. This made it easier to compare my estimates with the time recorded for each task.

## How I Used AI

I used OpenAI's ChatGPT/Codex assistant throughout much of the project for coding guidance, explanations, debugging, testing, documentation, and effort-report preparation. For the reporting work, I used GPT-6.1 Sol through Codex. I did not consistently record the versions used in earlier project sessions.

Representative requests included asking for complete updated code while preserving existing comments, sharing error messages for troubleshooting, and asking for help comparing project-board exports. I also requested spreadsheet formatting changes and help organizing this essay.

I used suggested code and explanations as starting points, then checked the results in the application. Some responses required follow-up instructions to preserve existing functionality or correct problems. For issue #89, adding review and correction forms to restroom detail pages, we worked through missing dependencies and a local database migration problem before checking the forms.

For the admin preview and queue-count work, we checked the displayed pending count and the behavior after approving or rejecting requests. These checks mattered because generated code still needed to fit our existing application.

I accepted much of the suggested structure, but other responses needed follow-up instructions or corrections. For the effort report, I reviewed entries, corrected names, and requested several formatting changes.

I did not separately time every AI interaction. My final-project records therefore have these limitations:

- Prompt engineering minutes were included in work sessions but not recorded separately.
- Generation and waiting minutes were not recorded separately.
- Verification minutes were included in testing and debugging but were not isolated from other checking work.

I cannot provide a reliable numerical breakdown afterward from the records available. Chat timestamps alone would include possible breaks and would not establish active work time.

AI assistance that produced or corrected code belonged within coding effort. Assistance with documentation, planning, and reporting belonged within non-coding effort. Using AI for most of a task did not mean that all of the task's time was prompting.

## What I Would Change Next Time

Next time, I would record estimates when creating issues and update actual effort after each session. I would pause timing for breaks and record coding, non-coding, and AI activities separately.

I would also divide larger features into smaller steps, including database work, interface changes, testing, and integration. This would make it easier to see what the estimate includes.

Finally, I would review the project boards regularly so that missing information could be addressed while the work was still fresh in my memory. I had already developed the habit of recording effort during the semester. My next step is making those records more consistent and detailed so they are more useful for planning.

Our [team effort report](https://github.com/manoa-bathroom-finder/manoa-bathroom-finder.github.io/blob/main/E57B-Team-Effort-Report.xlsx) contains the combined project records.
