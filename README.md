# Space & Tech News Aggregator 🚀

A lightweight, serverless news aggregator that fetches and displays the latest articles from the aerospace and technology sectors. Built for speed and simplicity, this project is designed to be easily deployed on Vercel's Edge network.

## ✨ Features

* **Real-Time Data:** Integrates with the public Spaceflight News API to pull the latest global articles automatically.
* **Responsive Design:** A clean, minimal UI built with vanilla HTML/CSS that works flawlessly on desktop and mobile.
* **Dark Mode:** Built-in theme toggle with `localStorage` persistence to reduce eye strain.
* **Infinite-Style Pagination:** Seamlessly load more articles without refreshing the page.
* **Serverless Ready:** Pre-configured for Vercel's zero-config deployments.

## 🛠️ Tech Stack

* **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6+)
* **Backend:** Node.js (Vercel Edge Functions)
* **API:** [Spaceflight News API v4](https://api.spaceflightnewsapi.net/v4/docs/)

## 🚀 Deployment Instructions

This project is optimized for a one-click deployment on [Vercel](https://vercel.com/).

1. Fork or clone this repository to your GitHub account.
2. Log into your Vercel dashboard.
3. Click **Add New...** -> **Project**.
4. Import your newly created repository.
5. Vercel will automatically detect the `public` and `api` directories. No custom build commands are required.
6. Click **Deploy**.

## 📂 Project Structure
```text
├── api/
│   └── app.js           # Serverless routing
├── public/
│   └── index.html       # Main UI and client-side logic
├── package.json         # Node.js dependencies and metadata
├── vercel.json          # Serverless routing configuration
└── README.md            # Project documentation
