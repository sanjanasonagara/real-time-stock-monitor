# Real-Time Stock Monitor

A real-time stock monitoring platform that helps users track live market movements, analyze stocks visually, and stay informed through personalized alerts and automated insights.

The application focuses on delivering timely and actionable market signals using real-time data, interactive charts, smart alerts, and background workflows.

---

## 🚀 Features

- **Secure Authentication**
  - Email and password-based authentication
  - User-specific data and protected routes

- **Real-Time Stock Dashboard**
  - Live stock prices
  - Interactive candlestick charts
  - Smart filters for quick analysis

- **Stock Search**
  - Fast and responsive search to find specific stocks
  - Company-level stock discovery

- **Watchlists & Alerts**
  - Create personalized watchlists
  - Set price or volume-based alert triggers
  - Receive instant email notifications when conditions are met

- **Daily Market Summaries**
  - Automated daily email summaries
  - Personalized updates based on user-selected stocks

- **Company Insights**
  - Financial data and key metrics
  - Analyst ratings
  - News sentiment and summaries

- **Automated & AI-Powered Workflows**
  - Background jobs for alerts and summaries
  - AI-generated market insights and digests

---

## 🧠 Problem Statement

Retail investors often miss important price movements and market signals due to delayed notifications and information overload.

This project solves that problem by providing real-time monitoring, custom alerts, and automated summaries, allowing users to stay informed without constantly tracking the market manually.

---

## 🛠 Tech Stack

- **Frontend:** Next.js 15, TypeScript  
- **UI & Styling:** Tailwind CSS, shadcn/ui  
- **Database:** MongoDB  
- **Authentication:** Better Auth (Email & Password)  
- **Workflows & Automation:** Inngest (real-time alerts, background jobs, AI workflows)  
- **Tooling:** Code Rabbit for AI-assisted code reviews  

---

## ⚙️ Architecture Overview

- Client-side UI built with Next.js and TypeScript
- Server-side logic handles authentication, stock data processing, and alert evaluation
- Background workflows manage:
  - Real-time alert triggers
  - Daily summary emails
  - AI-generated insights
- MongoDB stores user profiles, watchlists, alerts, and preferences

---

## 📌 Key Learnings

- Building production-ready full-stack applications
- Working with real-time data and external APIs
- Designing event-driven background workflows
- Implementing secure authentication and protected routes
- Structuring scalable and maintainable Next.js applications
- Handling async processing and automation

---

## 📦 Setup & Installation

```bash
# Clone the repository
git clone https://github.com/sanjanasonagara/real-time-stock-monitor.git

# Install dependencies
npm install

# Run the development server
npm run dev
