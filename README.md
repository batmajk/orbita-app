<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="media/orbita-motion.webp">
  <img src="media/orbita.jpg" alt="Orbita. Learn AI, island by island. Bit, a purple cat in mint sneakers, stands on a stack of colorful steps beside a floating green comma.">
</picture>

# Orbita

What would make me open a learning app again tomorrow? Sometimes I want to explore an unfamiliar topic. Most days I have five minutes and want to pick up where I left off. I designed Orbita around those two moments.

## Orbita in motion

https://github.com/user-attachments/assets/da06f73c-a788-40eb-9593-dd0debcf2eff

**[Download MP4](https://github.com/batmajk/orbita-app/raw/refs/heads/showcase/media/orbita.mp4)** (20 seconds, 1080p, 60 fps) &nbsp; · &nbsp; [Film description](#film-description) &nbsp; · &nbsp; [Credits](CREDITS.md)

## A world you can browse

I gave each of the ten topics its own island. Zoom in on **Basics** and you land in Starting Valley, where each stop is a course. Tap **World** and the same places appear in a list with their full names and your progress. Both routes lead to the same lessons.

![From left to right, the world map, a list of biomes with progress, and the three course stops in Starting Valley.](media/navigation.jpg)

## A shortcut for tomorrow

The map gives you a sense of the whole curriculum. It also adds a decision every time you come back. A single swipe brings up **Today**, where the next lesson, its duration and the button to open it share one card.

**Practice** lets you revisit a topic through a quiz or flashcards. The **Library** is where you can look up a term mid-task without starting a lesson.

![Today suggests a five-minute lesson. Practice shows topic quizzes. The Library has search and filters for finding a specific resource.](media/daily.jpg)

## What happens after a mistake?

One quiz asks why a model needs different photos of cats. If you choose “To make it copy one picture”, Bit, your little purple guide, explains what the model can learn from examples that vary. You can try the same question again, with the answers in a different order.

The result keeps both parts of the story. You passed the lesson and earned 20 XP. You also made one mistake along the way.

![An incorrect answer with an explanation and Try again, the corrected answer, and a lesson result showing two out of two after corrections and one mistake.](media/feedback.jpg)

## How I made it

I led the product and interaction design, set the visual direction and curated the curriculum. I used AI agents to write the code and help draft and translate the lessons. I used Astra to generate the initial concept for Bit.

Orbita runs as an installable web app built with React Native, Expo and TypeScript. WebGL draws the map. Once the offline copy is ready, you can study without a connection. Progress and notes stay on the device, and changing between English and Polish keeps your place. Videos and external references need a connection.

This repository is a design portfolio. The app, its source code and the course library remain private.

### Film description

Bit jumps off a purple step and winks. The world map opens into a list of topics. The camera moves to Starting Valley, then the Today dashboard shows a five-minute lesson. A learner misses a question about cats, reads the explanation and corrects their answer. The film ends with Bit celebrating the completed lesson. The soundtrack contains music and sound effects only.
