# Jesse Herrera's Interactive Portfolio

This is the source code for my personal portfolio website, built with Next.js and featuring a variety of interactive physics simulations. The goal was to create a memorable and engaging experience that showcases both my technical skills and my creative side.

## Features

- **Interactive Physics Simulations**: The site features three different physics simulations:
  1.  **Character Physics**: The main text content is composed of individual characters that can be scattered and will return to their original position.
  2.  **Particle Canvas**: A full-screen particle simulation that interacts with the user's cursor, running in a Web Worker for performance.
  3.  **Secret "Flying" Content**: A hidden physics simulation where content items fly around the screen.
- **Modern Tech Stack**: Built with the latest web technologies, including Next.js App Router, TypeScript, and React Hooks.
- **Responsive Design**: The website is fully responsive and provides a tailored experience for both desktop and mobile users.
- **Performance Optimized**: Uses Web Workers, `requestAnimationFrame`, and efficient data handling (ArrayBuffers) to ensure smooth animations.

## Tech Stack

- **Framework**: [Next.js](https://nextjs.org/) 14 (App Router)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) + Custom CSS with CSS Variables
- **Deployment**: [Vercel](https://vercel.com/)
