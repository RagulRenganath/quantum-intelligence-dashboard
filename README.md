# 🌐 Quantum Market Intelligence Dashboard

> **An automated, AI-driven executive briefing platform designed for high-level macroeconomic analysis, market sentiment tracking, and strategic financial planning.**

## 📑 Project Overview

In fast-paced corporate finance and algorithmic trading environments, raw news feeds are noisy and inefficient. The **Quantum Market Intelligence Dashboard** solves this by bridging real-time global news feeds with state-of-the-art Large Language Models (LLMs). 

Operating entirely serverless, this platform ingests live data and utilizes **Llama 3.3 (via Groq)** to synthesize the information into highly structured, bulleted executive briefings. It moves beyond simple summaries by forcing the AI to evaluate each macroeconomic event through a strict analytical framework: **Cause, Effect, and Mitigation**.

## ✨ Core Features

* **🧠 Automated Conceptual Analysis:** Translates raw RSS data into structured insights detailing the economic triggers (Cause), market impact (Effect), and strategic responses (Mitigation).
* **📊 Algorithmic Sentiment Pulse:** The AI evaluates the bullish/bearish nature of each event, assigning a real-time pulse score (0-100) with dynamic color-coded UI rendering (Green/Red/Orange).
* **⚡ Ultra-Low Latency Inference:** Powered by Groq's LPU inference engine, executing complex macroeconomic prompts in under 5 seconds.
* **💎 Premium Glassmorphism UI:** Built with a modern, bright-glass aesthetic featuring 3D Vanilla-Tilt physics, interactive background meshes, and a seamless cinematic "Focus Mode" for distraction-free reading.
* **🌍 Live Data Aggregation:** Taps directly into top-tier financial RSS feeds (e.g., WSJ, CNBC, The Hindu BusinessLine) using RSS-to-JSON converters, bypassing traditional API paywalls and rate limits.

## 🛠️ Technical Architecture

This project is a masterclass in lightweight, zero-dependency frontend engineering combined with advanced prompt architecture. 

* **Frontend:** HTML5, CSS3 (Custom Variables, Flexbox/Grid, Glassmorphism), Vanilla JavaScript (ES6+).
* **Physics Engine:** `vanilla-tilt.js` for 3D spatial transformations.
* **AI & Backend Integration:** RESTful API calls to **GroqCloud** running `llama-3.3-70b-versatile`.
* **Data Sourcing:** Live XML RSS feeds parsed dynamically via `rss2json` endpoints.

## 🚀 Quick Start & Installation

Because this platform is completely serverless, you can run it locally with zero build steps or package managers.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/quantum-intelligence-dashboard.git](https://github.com/yourusername/quantum-intelligence-dashboard.git)
