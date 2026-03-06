🌌 Attention Black Hole 2.0
AI-Powered Focus Monitoring & Distraction Visualization System
Attention Black Hole 2.0 is an interactive web application that analyzes user attention and detects distractions during work sessions. The system tracks behavior such as tab switching, inactivity, and interaction patterns to estimate focus levels in real time.
When distractions increase, the system visualizes productivity loss using a black hole metaphor, where the user's focus gradually gets pulled into a distraction zone. The project also includes a NASA-style Focus Control Dashboard and an AI chatbot assistant that provides focus recommendations and productivity tips.
This project was built as part of a 4-day capability sprint to demonstrate problem solving, execution, and creative system design.

🚀 Features

🧠 Real-Time Focus Detection

Detects attention levels using:
Tab switching
Window blur/focus events
User inactivity
Interaction patterns

🌌 Attention Black Hole Visualization
A visual system where:
High focus keeps the rocket stable
Increasing distractions pull it toward a black hole
Complete distraction results in a focus collapse event

📊 NASA-Style Focus Control Room Dashboard

Displays live productivity metrics such as:
Focus Score
Distraction Level
Session Time
Activity Status
Focus Heatmap
🤖 AI Productivity Chatbot
Built-in AI assistant that:
Answers productivity questions
Suggests focus techniques
Recommends break strategies
🔕 Smart Distraction Detection
Detects common productivity issues such as:
Frequent tab switching
Long idle periods
Attention loss patterns
🧘 Micro Break Suggestions
Suggests small breaks when focus drops significantly.
🧩 How It Works
The system estimates user attention using browser events.
Input Signals
The application listens for:
visibilitychange
blur
focus
mousemove
keydown
inactivity timers
Processing Logic
Example logic:
Copy code

if tab_switch_detected:
    distraction_score += 10

if idle_time > 30 seconds:
    distraction_score += 15

if frequent_switching:
    distraction_score += 20
Focus Score Formula
Copy code

Focus Score = 100 - Distraction Score
The score updates continuously and controls the rocket orbit animation around the black hole.
🖥️ Tech Stack
Frontend
React
Tailwind CSS
JavaScript
Vite
Visualization
Canvas / SVG animation
Custom UI animations
AI Assistant
AI chatbot integration (API based)
Deployment
Vercel / Netlify
