# Clock Workshop

A self-paced, self-correcting practice workshop for 3rd graders on reading analog clocks and elapsed time. It is aligned to Bridges in Mathematics Grade 3, Unit 4 Module 2 (Sessions 4 and 5). It's built for Chromebooks and runs as a single `index.html` file. There is no build step and no server code.

## What students do

- **Check-in (placement):** 3 questions per level, with no hints. Getting 2 of 3 right passes the level. The first level they don't pass becomes their working level ("My level" pill in the header).
- **7 levels, unlocked in order:** Read to 5 minutes, Read to the minute, Show the time (drag the hands), Minutes later, Crossing the hour, Going back in time, and Time stories. Getting 6 of 8 right on the first try moves the student up.
- **Coaching ladder:** after the 1st miss they get a diagnosis, after the 2nd the visual helpers turn on, and after the 3rd they get a step-by-step walkthrough. In Levels 5–7, the first miss unlocks a draggable clock and a prompt to draw a number line on their whiteboard. Level 7 has no clock.
- **Brass keys and game room:** each passed level earns a key. Collecting all 7 opens the game room: Clockwork Quest, Clock Racer, Time Blaster, Speed Read, Clock Match and Time Machine.
- **Clock button:** opens a large draggable clock with geared hands and no digital readout, usable in any activity.

## For teachers

- **Status light (header):** shows how the student has done over their last 24 practice problems. Green means at least 75% right on the first try with few walkthroughs. Yellow means some mistakes. Red means fewer than half right on the first try or frequent walkthroughs. Grey means fewer than 6 problems so far.
- Progress is saved in the browser's `localStorage` on each Chromebook. Nothing is sent anywhere, and there are no student names.
- Full screen button in the header. Every screen fits a 1366×768 Chromebook without scrolling.

## Hosting

Served with GitHub Pages from the `main` branch root. Students open the Pages URL.
