---
layout: essay
type: essay
title: "Software Engineering Beyond Web Development"
date: 2026-12-11
published: true
labels:
  - Software Engineering
  - Configuration Management
  - Agile Project Management
  - Coding Standards
---

<img class="img-fluid rounded mx-auto d-block mb-4" src="/img/software-engineering-reflection.png" alt="Illustrated cover about software engineering at UH Mānoa" style="width: 100%; max-width: 850px;">

## More Than Just Building Websites

When I first started learning web development, I focused on getting things to work on the screen. After working on a team project, I learned that there is more to building an application. A feature also needs to save the right information, work with other features, and be understandable to the people working on it.

I saw this while working with three teammates on Manoa Bathroom Finder, a web application that helps people find restrooms at the University of Hawaiʻi at Mānoa. Users can browse restrooms, read reviews, save favorites, and suggest corrections. Administrators review submissions and manage the restroom information.

We used TypeScript, React, Next.js, and Prisma to build the app. Along with learning these tools, I gained more experience with configuration management, agile project management, and coding standards. These concepts helped us organize our work and make changes to the same application.

## Configuration Management

Configuration management means keeping track of changes to software and its related files. We used Git and GitHub to save our work, track changes, and share code.

I used branches to keep my changes separate while working on a feature. Before merging, I checked my changes and prepared a pull request. This helped me see what I had changed and gave teammates a way to review the work.

For example, I worked on adding opening hours to restroom requests. At first, this might sound like adding two fields to a form. However, the change also involved the database and the admin approval process. The hours needed to be saved and applied correctly when an administrator approved a request.

Keeping this work on a branch helped me follow the changes across different files. It also helped me understand why commits matter. If something stopped working, I could look at earlier changes instead of trying to remember everything I had edited.

I can see myself using Git in future hardware or electrical engineering projects that involve software. For example, if a program controlling a device stopped working after an update, the code history could help me find what changed. Even though the project would be different, keeping track of changes would still be useful.

## Agile Project Management

Agile project management involves breaking a project into smaller tasks, working in stages, and adjusting plans when needed. Our team used GitHub issues and milestone boards to organize work across three milestones.

Each issue gave us a place to describe a task, assign someone to it, and track its progress. This helped because the app had several features that connected to each other. Working on one part often meant checking how it affected another part.

One task I worked on was adding review and correction forms to the restroom details page. Users could start a review or suggest a correction while looking at a restroom. I had to connect the forms to the existing actions and make sure suggested corrections went to the admin review queue.

The correction form also needed to show the current restroom information so users could suggest changes. This meant I had to think about what should happen when a field was changed and what should happen when it was left alone.

Having an issue for this work helped me focus on what needed to be completed. I also worked on the admin request preview, which showed me how the user's submission connected to the administrator's side of the app.

Comparing estimated and actual effort helped me understand that a small-looking feature can take longer than expected. Adding a form includes time for connecting it to the database, checking inputs, and fixing errors. I learned that I need to consider those steps when planning a task.

I could use the same approach in another engineering project. A team building a device could divide the work into circuit design, assembly, programming, and testing. Breaking the project into smaller tasks would make it easier to see what was finished and what still needed work.

## Coding Standards

Coding standards are guidelines that help developers write code in a consistent way. They include naming, indentation, formatting, and code organization.

Before working with a team, I mostly focused on whether I could understand my own code. During this project, I also had to think about whether my teammates could understand it. Clear names and organized code made it easier to follow changes across the application.

I used ESLint to check my code while working on the app. I also ran TypeScript checks and automated tests, and I tested features manually. Each check helped with a different part of the work.

For example, while working on opening hours, I had to fix how a test selected visible elements on the page. This taught me to read the error and understand what the test was checking. A failed test did not always mean the feature itself was wrong.

Adding the contribution forms was another example. The restroom details page already had information, photos, reviews, and admin controls. I needed to add the forms while keeping those parts working. Organizing the new code made the changes easier to follow.

These habits can also apply outside web development. In software connected to hardware, clear variable names and functions can help someone understand what the program is doing. If another person needs to fix or update it later, readable code can make that work easier.

## What I Learned

Working on Manoa Bathroom Finder helped me understand that finishing a feature means more than seeing it on the page. I also needed to check that it saved information correctly, handled different inputs, and worked with the rest of the app.

Configuration management helped me track changes. Project management helped me organize tasks and work with teammates. Coding standards helped me write code that was easier to read and maintain.

I am interested in electrical engineering, hardware, and industrial automation as well as software. Although the tools may be different in future projects, I can still use what I learned about planning, tracking changes, communicating, and testing.

<p class="text-center text-muted" style="font-size: 12px;">
  <em>Cover image generated using ChatGPT.</em>
</p>
