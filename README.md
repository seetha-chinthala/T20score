🏏 T20 Cricket Match Scoreboard

A modern, interactive T20 cricket scoreboard built using HTML, CSS, and JavaScript.
This project simulates a full T20 match with automatic innings switching, live score updates, and a match result popup.

📁 Project Structure
t20-cricket-scoreboard/
│
├── index.html    # Match layout and UI structure
├── style.css     # Glassmorphism UI styling
└── script.js     # Match logic and scoring engine

🎮 Match Simulation Overview

Match Type: T20
Overs: 20 (120 balls)
Teams: INDIA vs AUSTRALIA

The scoreboard dynamically updates:

Runs, wickets, and overs

Batting and bowling teams

Target and remaining runs (2nd innings)

Match result after completion

🖥️ UI Preview – Live Match (2nd Innings)
Batting Team

INDIA 🏏
Score: 168 / 5
Overs: 18.4

Bowling Team

AUSTRALIA 🎯

📊 First Innings Summary

1st Innings:
AUSTRALIA 162 / 8 (20.0 overs)

🎯 Target Information

Target: 163 runs
Remaining: 15 runs from 8 balls

🔘 Ball Input Controls

DOT (.)

Runs: 1, 2, 3, 4, 6

Wicket (W)

Extras: Wide, No Ball

Each button updates the scoreboard in real time.

🔄 Match Flow Logic

First Innings

Ends after 20 overs or 10 wickets

Buttons temporarily disabled

Automatic Innings Switch

Teams swap batting and bowling

Target calculated automatically

Second Innings

Live target and remaining runs shown

Match ends when:

Target is chased, or

Overs / wickets are exhausted

Result Popup

Winning team name & logo displayed

Final score shown

🎨 UI & Design Highlights

Glassmorphism scoreboard card

Stadium background with dark overlay

Team flags displayed dynamically

Responsive button grid

Smooth hover effects

Clean typography for readability

⚙️ Technologies Used

HTML5 – Structure

CSS3 – Styling & layout

JavaScript – Match logic and DOM updates



**✅ Key Features Summary

Automatic innings management

Accurate over & ball calculation

Live target display

Professional scoreboard layout

Match result popup

Clean separation of UI, style, and logic
