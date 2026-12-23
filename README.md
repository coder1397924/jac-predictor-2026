# JAC Delhi 2026 — Cutoff Prediction Engine

An interactive JAC Delhi admission prediction platform that helps JEE Main aspirants explore college and branch possibilities using historical cutoff trends, official admission data and an AI-powered counselor.

[**🌐 Live Application →**](https://jac-predictor-2026.vercel.app/)
<!-- Add your actual application screenshots in the assets folder -->

<p align="center">   <img src="docs/images/dashboard.png" alt="JAC Delhi Predictor Dashboard" width="100%" > </p>

<p align="center">  <img src="docs/images/predictions.png" alt="JAC Delhi Cutoff Predictions" width="49%" >   <img src="docs/images/trends.png" alt="Historical Cutoff Trends" width="49%" > </p>

---

## Overview

Choosing the right college and engineering branch through JAC Delhi counselling can be challenging. This project aims to make that process easier by bringing historical cutoff information, admission-round predictions and AI-assisted guidance into one interactive platform.

The prediction engine combines historical cutoff trends with available official 2026 admission data to estimate how closing ranks may move across subsequent counselling rounds.

The platform covers:

- Delhi Technological University (DTU)
- Netaji Subhas University of Technology (NSUT)
- Indraprastha Institute of Information Technology Delhi (IIIT-Delhi)
- Indira Gandhi Delhi Technical University for Women (IGDTUW)

**Current data scope:** 2026 admission cycle. This repository will be updated when the next admission cycle's official cutoff data becomes available.

## Features

| Feature                | Description                                                               |
| ---------------------- | ------------------------------------------------------------------------- |
| Rank-based predictions | Explore possible college and branch options using your JEE Main CRL rank. |
| Category filters       | Filter results by applicable admission categories.                        |
| Delhi / Outside Delhi  | Explore Home State and Outside Delhi admission cutoffs.                   |
| Gender filters         | Switch between Gender Neutral and Female-only options where applicable.   |
| Historical trends      | Explore five years of cutoff movement (2021–2025).                        |
| AI JAC Counselor       | Ask admission-related questions with context from the prediction data.    |
| Driving insights       | Explore factors that may influence admission-round movements.             |
| Interactive dashboard  | View predictions, historical charts and insights in one interface.        |

## How the Prediction Engine Works

The prediction engine uses historical admission patterns and available official cutoff data as its foundation.

Its main components include:

1. **Historical analysis:** Examines previous years' closing ranks and movement between counselling rounds.
2. **Round-based estimation:** Uses historical movement patterns to estimate subsequent-round closing ranks.
3. **Category-specific calculations:** Accounts for differences in category, gender and Delhi-region eligibility.
4. **Prediction scenarios:** Presents different possible outcomes rather than treating an estimate as a guaranteed admission result.

> **Important:** Predictions are estimates, not official counselling results or admission guarantees. Actual cutoffs depend on seat availability, candidate preferences, withdrawals and counselling decisions.

## AI JAC Counselor

The integrated AI counselor provides conversational assistance for admission-related queries.

It uses the candidate's selected admission context and prediction information to help explain possible college and branch options.

The AI counselor is intended as an additional guidance tool. Candidates should always verify important admission decisions against official JAC Delhi notices and counselling information.

## Technology Stack

| Layer          | Technologies                    |
| -------------- | ------------------------------- |
| Frontend       | React, TypeScript, Tailwind CSS |
| Charts & UI    | Recharts, Lucide React          |
| Backend        | Node.js, Express.js             |
| AI Integration | Google Gemini API               |
| Build Tools    | Vite, TypeScript, ESLint        |

## Getting Started

### Prerequisites

- Node.js and npm
- Google Gemini API key (for AI Counselor functionality)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/coder1397924/jac-predictor-2026.git
cd jac-predictor-2026
```

**2. Install dependencies**

```bash
npm install
```

**3. Configure environment variables**

Create a `.env` file in the project root and configure the required values:

```env
GEMINI_API_KEY=your_gemini_api_key
APP_URL=http://localhost:3000
```

Keep your API key private. Never commit your `.env` file or expose secret keys in frontend code.

**4. Start the development server**

```bash
npm run dev
```

Open the local URL printed in your terminal.

### Available Scripts

| Command         | Purpose                      |
| --------------- | ---------------------------- |
| `npm run dev`   | Start the development server |
| `npm run build` | Build the application        |
| `npm run start` | Start the production server  |
| `npm run lint`  | Run TypeScript checks        |

## Data & Disclaimer

This project is an independent educational tool and is not affiliated with JAC Delhi, DTU, NSUT, IIIT-Delhi or IGDTUW.

Cutoff information and admission-related decisions should be checked against official sources.

Predictions are generated from historical patterns and available data. They should not be interpreted as guaranteed admission outcomes.

## Project Status

**Current release:** JAC Delhi 2026

The existing application focuses on the 2026 admission cycle. Future updates will incorporate the next admission cycle's official data and corresponding prediction improvements.

## Author

**Alok Kumar**

GitHub: [@coder1397924](https://github.com/coder1397924)

---

\<p align="center">
&#x20; Built to make JAC Delhi admission research more accessible.
\</p>
