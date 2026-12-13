---
layout: project
type: project
image: img/manoa-bathroom-finder-square.png
title: "Manoa Bathroom Finder"
date: 2026-12-12
published: true
labels:
  - TypeScript
  - Next.js
  - React
  - PostgreSQL
  - Software Engineering
summary: "A team project that helps the UH Mānoa community find campus restrooms, read reviews, and suggest updates."
---

## About the Project

Manoa Bathroom Finder is a web application that I worked on with three teammates for ICS 314 at the University of Hawaiʻi at Mānoa. The app helps people find restrooms on campus and check information before visiting them.

Users can browse a restroom directory, view locations on a map, read reviews, and check details such as accessibility and opening hours. Signed-in users can save favorites, write reviews, and suggest corrections. Administrators review submissions and manage restroom information.

<img class="img-fluid rounded mb-3" src="/img/restroom-details.png" alt="Manoa Bathroom Finder restroom details page">

*The restroom details page brings information about a campus restroom into one place.*

## How the App Works

We built the app with Next.js, React, and TypeScript. The app stores its data in PostgreSQL and uses Prisma to work with the database. We also used Bootstrap for the interface and Leaflet for the campus map.

The directory lets users browse campus restrooms and narrow down their choices. Each restroom has a details page where users can learn more about it.

<img class="img-fluid rounded mb-3" src="/img/directory.png" alt="Manoa Bathroom Finder restroom directory">

*The directory helps users browse the restrooms available on campus.*

## My Contribution

I worked on several parts of the app across our three project milestones. Early in the project, I helped with the interface mockups and project documentation. I later worked on the navigation bar, restroom directory, details page, and parts of the data model.

During the final milestone, I worked on favorites, opening hours, and an admin-only link for editing restroom information. I also added review and correction forms directly to the restroom details page so users could contribute while looking at the restroom.

For the correction form, I worked on filling in the existing restroom information and sending suggested changes to the admin review queue. I also helped improve the admin request preview and the navigation count for pending requests.

<img class="img-fluid rounded mb-3" src="/img/detail-contribute.png" alt="Buttons for writing a review or suggesting a correction on the restroom details page">

*Users can start a review or suggest a correction from the restroom details page.*

## Challenges

One challenge was making sure changes worked across the whole app. Adding opening hours involved more than putting new fields on a form. The information also needed to be stored in the database, shown to administrators, and applied when a request was approved.

Another challenge was connecting new forms to the existing pages without breaking features that were already working. When I added the contribution forms, I had to keep the restroom information, reviews, photos, and admin controls working together.

These tasks helped me understand why a small change on the screen can require work in several different files.

## Testing and Teamwork

We used GitHub issues and milestone boards to organize our work. I used branches and pull requests for app changes and checked the results before merging.

I ran linting and TypeScript checks while working on my changes. I also tested features manually and worked through problems found by our automated checks. For example, while checking the opening-hours changes, I had to fix how a test selected visible elements on the page.

Working with teammates also meant paying attention to changes happening in other parts of the app. I learned to check how my work connected to theirs and to keep the project documentation updated.

## What I Learned

This project gave me more experience building a web application with a team. I practiced working with React components, TypeScript, database changes, forms, and admin features.

I also learned to give myself more time for testing and debugging. Getting a feature to appear on the page was only part of the work. I still needed to check that it saved the right information, handled different inputs, and worked with the rest of the app.

Seeing the project develop across three milestones helped me better understand how planning, coding, testing, and teamwork fit together.

## Project Links

- [Try the application](https://manoa-bathroom-finder.vercel.app/)
- [Visit the project website](https://manoa-bathroom-finder.github.io/)
- [View the source code](https://github.com/manoa-bathroom-finder/manoa-bathroom-finder)
- [View our GitHub organization](https://github.com/manoa-bathroom-finder)
