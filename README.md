# Job-skill-decoder
AI-powered web app that turns confusing job &amp; internship descriptions into plain-English summaries, prioritized skill lists, and interactive learning checklists. Built with the Gemini API for Hack Day 2026 
# Job Skill Decoder 🚀

An AI-powered web application built for **Hack Day 2026 (Challenge 05: Job Skill Decoder)** that helps students decode complex job and internship descriptions into plain-English summaries and beginner-friendly learning roadmaps.

## ✨ Features
- **Plain-English Role Breakdown:** Explains what the role actually involves day to day without corporate jargon.
- **Categorized Skill Extraction:** Separates **Technical Skills & Tools** (with High/Medium/Low priority tags) from **Soft Skills & Qualifications**.
- **"Start Here" Spotlight:** Highlights the top 3 highest-impact skills a beginner should learn first.
- **Interactive Learning Checklist:** Track your progress with checkboxes saved in `localStorage` and a live **% Ready** progress bar.
- **Quick Demo Samples & Fallback Mode:** Includes built-in sample descriptions (*Software Engineer Intern*, *Data Analyst Intern*, *UI/UX Design Intern*) and a Demo Mode toggle for offline presentations.
- **Export Roadmap:** Copy or download your decoded skill roadmap as a Markdown (`.md`) file.

## 🛠️ Tech Stack
- **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript
- **AI / Google Ecosystem:** Gemini API (`gemini-2.5-flash`) with structured JSON output
- **Persistence:** Browser `localStorage`

## 🚀 How to Run Locally
1. Clone or download this repository.
2. Open `index.html` in any modern web browser.
3. Click one of the **Load Sample** buttons (or paste your own job description) and click **Analyze**.
4. *(Optional)* Click **API Key** in the top bar to enter your own Google AI Studio Gemini API key for live analysis.

> **Security Note:** Never hardcode or commit your Gemini API key to a public repository. Enter it directly inside the app's UI during use.

## 🌐 Live Demo
- **Live Site:** https://sites.google.com/view/jobskilldecoder/full-page-embed
