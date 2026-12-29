<p align="center">
  <img src=".github/assets/crimson-overview.svg" width="100%" alt="ArthSaarthi AI — financial intelligence prototype with FastAPI, NumPy, Monte Carlo simulation and Ollama."/>
</p>

# ArthSaarthi AI

**ArthSaarthi** is an AI-powered financial planning platform that helps users understand their money, generate personalized investment plans, track financial goals, and ask an intelligent advisor questions about their portfolio.

It combines **financial computation**, **goal planning**, **live market data**, **Monte Carlo simulation**, and **LLM-based AI advice** into one simple and interactive application.

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-171017?style=for-the-badge&amp;logo=python&amp;logoColor=FB7185"/>
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-171017?style=for-the-badge&amp;logo=fastapi&amp;logoColor=FB7185"/>
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-171017?style=for-the-badge&amp;logo=numpy&amp;logoColor=FB7185"/>
  <img alt="Ollama" src="https://img.shields.io/badge/Ollama-171017?style=for-the-badge&amp;logo=ollama&amp;logoColor=FB7185"/>
  <img alt="Docker" src="https://img.shields.io/badge/Docker-171017?style=for-the-badge&amp;logo=docker&amp;logoColor=FB7185"/>
</p>

<p align="center"><a href="#features">Features</a> · <a href="#system-architecture">Architecture</a> · <a href="#installation">Installation</a> · <a href="#financial-engine">Financial engine</a> · <a href="https://github.com/AadiXLab">Developer portfolio</a></p>

## System architecture

The documented design separates numerical financial calculations from the LLM-powered explanation layer.

```mermaid
flowchart TD
    A[User profile and goals] --> B[FastAPI request validation]
    B --> C[Financial computation engine]
    C --> D[Allocation and goal analysis]
    C --> E[Monte Carlo simulation]
    C --> F[Market data integration]
    D --> G[Saved financial plan]
    E --> G
    F --> G
    G --> H[Dashboard and plan results]
    G --> I[Structured conversation context]
    J[User question] --> I
    I --> K[Ollama / Llama 3]
    K --> L[Conversational explanation]
```

| Layer | Responsibilities |
| :-- | :-- |
| **Backend API** | Request handling, validation and plan integration |
| **Quantitative engine** | Allocation calculations, goal forecasting and Monte Carlo simulations |
| **Data layer** | Saved plan data and external market-data integration |
| **LLM layer** | Conversational explanations grounded in plan context |

> **Repository scope:** Educational and demonstration prototype. The backend and computation modules are present in the public repository. The React dashboard is described in the original project documentation, but `frontend/package.json` was not present in the checked public branch. The frontend setup steps below apply only when the corresponding frontend source is available. This project is not represented as a production investment advisory service.

---

## Table of Contents

* [Overview](#overview)
* [Features](#features)
* [How It Works](#how-it-works)
* [Tech Stack](#tech-stack)
* [Project Structure](#project-structure)
* [Installation](#installation)
* [Environment Setup](#environment-setup)
* [Running the Project](#running-the-project)
* [How the AI Advisor Works](#how-the-ai-advisor-works)
* [Goals Module](#goals-module)
* [Financial Engine](#financial-engine)
* [Future Improvements](#future-improvements)
* [License](#license)

---

## Overview

Most people struggle to understand:

* how much they should invest,
* where they should invest,
* whether their portfolio is too risky,
* how long it will take to achieve a goal,
* and how their financial plan may change in different market conditions.

**ArthSaarthi** solves this by providing:

* a clean dashboard,
* AI-based financial advice,
* goal-based planning,
* live stock integration,
* portfolio analysis,
* and financial simulations.

The platform is designed to behave like a real financial assistant rather than just a static calculator.

---

## Features

### 1. User Profile Setup

Users can enter their:

* name
* location
* annual income
* monthly expenses
* risk tolerance
* financial goals

This profile is used to generate a personalized investment plan.

### 2. Smart Portfolio Generation

The system automatically creates a portfolio based on:

* user income
* expenses
* investment horizon
* risk profile

It suggests a suitable allocation across asset classes such as equity, debt, and gold.

### 3. Monte Carlo Simulation

A Monte Carlo model is used to estimate possible future portfolio outcomes.

It helps answer:

* What is the best-case outcome?
* What is the worst-case outcome?
* What is the most likely result?

### 4. Goal Planning

Users can add goals such as:

* buying a car
* buying a house
* travel planning
* retirement planning

The system calculates:

* target amount
* current savings
* remaining amount
* monthly investment needed
* feasibility of the goal

### 5. AI Financial Advisor

Users can ask questions like:

* Is my portfolio risky?
* How can I improve returns?
* Can I reach my goal faster?
* Should I increase equity or debt?

The AI gives personalized answers based on the saved portfolio plan.

### 6. Live Stock Data

The platform integrates live market stock data to make recommendations more realistic and market-aware.

### 7. Financial Health Insights

The system can also be extended to show:

* financial health score
* portfolio health score
* goal achievement prediction
* what-if analysis

---

## How It Works

The app works in two major layers:

### Part 1: AI Integration Layer

This layer connects the frontend, backend, and local LLM model.

Flow:

1. The user asks a question in the advisor chat.
2. The frontend sends the question and computation ID to the backend.
3. The backend loads the saved portfolio plan.
4. A structured prompt is built from the user’s data.
5. The prompt is sent to the LLM (Ollama / Llama3).
6. The AI response is returned to the frontend.

### Part 2: Financial Computation Layer

This layer performs the actual financial calculations.

Flow:

1. The user fills profile details.
2. The backend validates the data.
3. The engine calculates portfolio allocation.
4. Monte Carlo simulation is performed.
5. Goal analysis is generated.
6. Live stock suggestions are fetched.
7. The final plan is stored and sent back to the dashboard.

---

## Tech Stack

### Frontend

* React.js
* React Router
* Recharts
* Framer Motion
* localStorage

### Backend

* FastAPI
* Python
* Pydantic
* JSON logging
* REST APIs

### AI / LLM

* Ollama
* Llama3

### Financial Computation

* NumPy
* Monte Carlo simulation
* SIP calculations
* Sharpe ratio logic
* Goal forecasting

### Market Data

* yfinance

---

## Project Structure

```bash
ArthSaarthi/
├── api/
│   ├── main.py
│   ├── routes.py
│   ├── db.py
│   ├── models.py
│   └── ...
├── finance_engine/
│   ├── engine.py
│   ├── logger.py
│   ├── monte_carlo.py
│   ├── market_data.py
│   ├── mathlib.py
│   └── schemas.py
├── frontend/
│   └── src/
│       ├── pages/
│       │   ├── Dashboard.jsx
│       │   ├── Profile.jsx
│       │   ├── Goals.jsx
│       │   ├── Portfolio.jsx
│       │   ├── Advisor.jsx
│       │   └── ...
│       ├── components/
│       │   └── Layout/
│       │       ├── Layout.jsx
│       │       ├── Sidebar.jsx
│       │       └── Topbar.jsx
│       └── api.js
└── README.md
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/AadiXLab/ArthSaarthi-LLM-Powered-Financial-Intelligence-System-.git
cd ArthSaarthi-LLM-Powered-Financial-Intelligence-System-
```

### 2. Install backend dependencies

```bash
pip install -r requirements.txt
```

### 3. Install frontend dependencies (if frontend source is available)

```bash
cd frontend
npm install
```

---

## Environment Setup

### Backend

Make sure your backend environment supports:

* Python 3.10+
* FastAPI
* Ollama running locally
* yfinance installed

### Optional `.env`

You can create a `.env` file if needed for:

* database URL
* API keys
* local LLM configuration

Example:

```env
OLLAMA_URL=http://localhost:11434
```

---

## Running the Project

### Start the backend

From the project root:

```bash
uvicorn api.main:app --reload
```

### Start the frontend (if frontend source is available)

From the frontend folder:

```bash
npm run dev
```

### Start Ollama

In a separate terminal:

```bash
ollama serve
```

And make sure the model is available:

```bash
ollama run llama3
```

---

## How the AI Advisor Works

The AI advisor is a conversational layer on top of the user’s financial plan.

### Input

* user question
* saved portfolio data
* goal information
* chat history

### Processing

* backend fetches the computation
* summary is prepared
* prompt is generated
* prompt is sent to the LLM

### Output

* explanation of portfolio
* personalized financial suggestions
* goal-based guidance

This makes the system feel like a real financial assistant.

---

## Goals Module

The goals module helps users track long-term financial plans.

### Example goals

* Buy a car
* Buy a house
* Travel abroad
* Build emergency savings

### Goal tracking includes

* target amount
* current savings
* remaining amount
* years to achieve
* monthly SIP needed
* progress percentage

This feature helps users understand whether their goal is realistic and how much they should invest every month.

---

## Financial Engine

The financial engine is the core logic of ArthSaarthi.

It handles:

* asset allocation
* risk-based suggestions
* return estimation
* volatility estimation
* Monte Carlo simulation
* live stock suggestions
* goal feasibility calculations

This part turns raw financial information into actionable planning.

---

## Future Improvements

Some useful upgrades you can add later:

* database login system
* multi-user cloud storage
* goal-linked AI recommendations
* real-time stock charts
* risk score visualization
* financial health score
* mobile responsive improvements
* deployment to cloud

---

## License

This project is created for educational and demonstration purposes.
You may add your preferred license later, such as MIT.

---

## Final Note

**ArthSaarthi** is an AI-powered financial planning platform that combines:

* financial computation
* goal planning
* Monte Carlo simulation
* live stock data
* and intelligent AI-based financial advice

into one unified system.

It is designed as an academic prototype to demonstrate financial computation and conversational AI in a single interface.

<p align="center"><code>&lt; MODEL. SIMULATE. EXPLAIN. /&gt;</code></p>
