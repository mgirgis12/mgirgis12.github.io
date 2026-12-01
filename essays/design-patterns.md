---
layout: essay
type: essay
title: "Why Reinvent the Wheel? Design Patterns in Software Engineering"
date: 2026-12-01
published: true
labels:
  - Software Engineering
  - Design Patterns
  - React
  - Prisma
---

<img class="img-fluid mx-auto d-block mb-4"
     src="../img/design-patterns.png"
     alt="Software design patterns and reusable building blocks"
     style="width: 75%; border-radius: 8px;">

Imagine building a house without a blueprint. You might eventually figure out where everything belongs, but it would take more time, and you would probably make unnecessary mistakes along the way. Software development works in a similar way. Instead of starting from scratch every time we face a problem, we can use solutions that other developers have already found effective. These solutions are known as design patterns.

## Learning from Existing Solutions

**Design patterns** are reusable approaches to common problems in software development. They are not complete pieces of code that we can simply copy and paste. Instead, they provide a general structure that developers can follow and adjust based on their project's needs.

There are three main categories of classic design patterns: **creational, structural, and behavioral**. Creational patterns focus on how objects are created, structural patterns focus on how different parts of a system work together, and behavioral patterns focus on how objects communicate and interact.

What I find interesting about design patterns is that developers can use them without necessarily realizing that they are following a specific pattern.

## From Theory to Real Code

For our final project, my team is developing Manoa Bathroom Finder, a web application that helps UH Mānoa students find bathrooms around campus. The application includes bathroom information, search filters, ratings, and user and admin dashboards. Looking at our project's code, I noticed several examples of design patterns.

One example is the **Singleton Pattern**, which is a creational design pattern. In our `prisma.ts` file, we use the following code:

```typescript
export const prisma = globalForPrisma.prisma ?? new PrismaClient({ adapter });

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma;
}
```

Instead of always creating a new Prisma client, this code checks whether an existing instance is available. This Singleton-style approach helps prevent unnecessary client instances, especially during development when the application frequently reloads. Both our `dashboardData.ts` and `adminData.ts` files use this shared Prisma client to retrieve information from the database.

Another example is the **Adapter Pattern**, which is a structural design pattern. Our project uses the PostgreSQL adapter for Prisma:

```typescript
const adapter = new PrismaPg({ connectionString });
```

This adapter allows Prisma to work with PostgreSQL through a compatible interface. I think of it like a travel adapter that allows a charger to work with a different electrical outlet. Instead of changing the entire system, an adapter helps different technologies work together.

Both examples can be found in our project's [prisma.ts file](https://github.com/manoa-bathroom-finder/manoa-bathroom-finder/blob/main/src/lib/prisma.ts).

## Keeping Everything Organized

Our project also follows **component-based design**. One example is our `BathroomDirectoryClient` component, which allows users to search, filter, and sort bathrooms around campus. We use React Bootstrap components such as cards and badges to display bathroom information, including ratings, accessibility, and amenities.

Instead of manually creating a separate card for every bathroom, we use the same card structure to display information for each bathroom. This keeps the design consistent and makes the code easier to update and maintain.

Another example is **separation of concerns**. Our `dashboardData.ts` and `adminData.ts` files handle database queries and organize information for the user and admin dashboards. Keeping database operations separate from the user interface makes our code easier to understand and maintain, especially when multiple team members are working on different features.

Although these are broader software design approaches, they share the same goal of making software easier to develop and maintain.

## Building for the Future

Before learning about design patterns, I mainly focused on getting my code to work. However, software engineering is not just about making something work. It is also about making sure the code is organized, reusable, and easy for other developers to understand.

Working on a team project has helped me see why these concepts matter. As a project grows, having a clear structure becomes more important. Design patterns give developers a starting point for solving problems without having to reinvent the wheel every time.

I hope to apply what I learned about design patterns to future projects and become better at writing clean, organized, and reusable code.

---

*AI Acknowledgment: I used ChatGPT to help organize my ideas, and generate the illustration.*
