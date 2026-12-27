# Digitized Skinner Box (Operant Conditioning Simulator)

An interactive, browser-based **Skinner Box (Operant Conditioning Chamber)** designed for psychology students and educators. Instead of only observing an animal from the outside, the simulator places the learner in the position of the subject (a rat or a pigeon) inside a transparent 2.5D chamber so they can experience operant conditioning, discriminative stimuli, and reinforcement schedules firsthand.

## Key Features

### 1. Guided 6-Step Experiential Flow
* **Step 1 (The Chamber):** Introduces the empty transparent glass box with the electrified grid floor and red/green indicator lights.
* **Step 2 (Subject Selection):** Allows the user to choose whether to participate as a **Rat** or a **Pigeon**.
* **Step 3 (Placement):** Places the chosen subject onto the grid floor inside the chamber while keeping the response lever and food dispenser hidden.
* **Step 4 (Exploration Phase):** Gives a single goal ("Collect 5 pellets to win") without revealing how. Exploring the wrong areas of the chamber triggers the red warning light followed by a simulated grid shock (visual sparks, screen shake, sound, and mobile vibration). Discovering the hidden lever zone lights the green indicator, reveals the food dispenser, and delivers the first pellet.
* **Step 5 (Conditioning & Live Cumulative Recorder):** Reveals the response lever permanently alongside a live **Cumulative Recorder**. The user collects the remaining pellets up to 5/5 while observing real-time behavioral curves across different reinforcement schedules.
* **Step 6 (Full Apparatus Reveal & Session Review):** Displays the complete labeled Skinner Box diagram alongside the frozen cumulative record, session metrics, and a breakdown of operant conditioning concepts.

### 2. Interactive Cumulative Recorder
* **Session-Start Timing:** Starts recording from the beginning of the session at `0` responses, drawing flat horizontal lines during pauses.
* **Selectable Reinforcement Schedules:** Compare response patterns across five classic schedules:
  * **FR 1** (Continuous Reinforcement)
  * **FR 5** (Fixed Ratio 5)
  * **VR 5** (Variable Ratio 5)
  * **FI 10s** (Fixed Interval 10 seconds)
  * **VI 10s** (Variable Interval 10 seconds)
* **Reinforcement Pips:** Draws a small downward diagonal pip only when a pellet is actually delivered.
* **Auto-Scaling & Pen Reset:** Automatically adjusts axes and resets the pen to zero after 50 responses while keeping the total response count intact, mirroring a mechanical kymograph recorder.
* **Session Metrics:** Calculates total session time, total responses, pellets delivered, and average response rate (`total responses / total session time in seconds * 60`).
* **Session Controls:** Ends and freezes the record automatically upon delivery of the 5th pellet, with options to **Restart** (refill pellets and clear the record) or **End Session** early.

## How to Run Locally or Host on GitHub Pages

This project is built as a single, self-contained `index.html` file with zero external dependencies.

1. Download or clone this repository.
2. Open `index.html` directly in any modern desktop or mobile web browser.
3. To host on **GitHub Pages**, go to **Settings > Pages**, select the `main` branch and `/ (root)` folder, and click **Save**.

## Educational Use

Designed for introductory psychology, learning theory, and experimental psychology classrooms to demonstrate:
* Operant conditioning and trial-and-error learning
* Positive reinforcement (pellet delivery) and positive punishment (grid shock)
* Discriminative stimuli (green vs. red indicator lights)
* Reading cumulative records (slope as response rate, flat segments as pauses, and pips as reinforcers)

## License & Copyright

**All rights reserved. Sarah Qureshi © 2026**

This simulator is free for personal, educational, and non-commercial classroom use. Unauthorized copying, redistribution, modification, or creation of derivative works is strictly prohibited without prior written permission. See the [LICENSE](LICENSE) file for full details.

## Contact

Created by **Sarah Qureshi**  
For permissions, feedback, or academic inquiries: [sarahqureshipsych@gmail.com](mailto:sarahqureshipsych@gmail.com)
