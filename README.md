# CreatorIQ – Creator Analytics & Content Performance Dashboard

CreatorIQ is a full-stack analytics dashboard designed to bring content performance, audience metrics, and sponsorship information together in one place.

The project focuses on helping content creators understand how their content performs across different social media platforms through a centralized dashboard.

Built using **React, FastAPI, and PostgreSQL**, with YouTube Data API v3 integration.

> Developed as part of the **Infosys Springboard Internship 7.0 (B2)**, under the project theme *Content Intelligence Platform for Social Media Performance and Creator Growth Analytics*.

---

## Table of Contents

- [Features](#features)
- [Data Sources](#data-sources)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
- [Roadmap](#roadmap)
- [Author](#author)

---

## Features

| Module | Description |
|---|---|
| **Dashboard Overview** | Displays total content, views, reach, and engagement rate, along with engagement trends and follower growth charts. |
| **Content Analytics** | Compares views, likes, comments, reach, and engagement across platforms and highlights top-performing content. |
| **Audience Analytics** | Provides insights into audience distribution and engagement patterns. |
| **Growth & Trends** | Visualizes performance, follower growth, and engagement over time. |
| **Revenue & Sponsorships** | Provides revenue analytics and helps manage sponsorship and collaboration records. |
| **Reports** | Provides summarized analytics and performance reports. |
| **Notifications** | Displays updates within the application. |

---

## Data Sources

CreatorIQ uses a combination of API-based data and predefined datasets.

| Platform | Data Source |
|---|---|
| YouTube | YouTube Data API v3 |
| Instagram | Predefined sample dataset |
| LinkedIn | Predefined sample dataset |
| TikTok | Predefined sample dataset |

### YouTube API Integration

One of the key integrations in this project is the **YouTube Data API v3**.

The application allows a YouTube video to be synchronized using its unique video ID. The backend retrieves the publicly available video information and stores it in PostgreSQL.

The following information is retrieved:

- Video title
- View count
- Like count
- Comment count
- Publication date

The synchronization process also checks whether the video already exists in the database. If it does, the existing record is updated instead of creating a duplicate.

**Data limitations:**
- Watch time is not available through the public video statistics endpoint.
- Reach is approximated using the video's view count.
- Other platforms currently use predefined datasets rather than live API integrations.

### YouTube Data Flow

```text
YouTube Video ID
       |
       v
YouTube Data API v3
       |
       v
FastAPI Backend
       |
       v
Data Transformation
       |
       v
PostgreSQL Database
       |
       v
CreatorIQ Dashboard
```

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Data Visualization | Recharts |
| Authentication | JWT |
| External API | YouTube Data API v3 |

---

## Architecture

CreatorIQ follows a frontend-backend architecture in which the React application communicates with the FastAPI backend through REST APIs.

```text
React (Vite)
     |
     | REST API
     v
FastAPI Backend
     |
     +------> SQLAlchemy ------> PostgreSQL
     |
     +------> YouTube Data API v3
```

- **Frontend:** Handles the dashboard interface, user interactions, and data visualizations.
- **Backend:** Manages API requests, application logic, YouTube integration, and data processing.
- **Database:** PostgreSQL stores content records and other application data.

---

## Project Structure

```text
CONTENT-CREATOR-ANALYTICS/
│
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       └── services/
│
├── backend/
│   ├── app/
│   │   ├── models/
│   │   ├── routers/
│   │   ├── services/
│   │   └── db/
│   │
│   └── requirements.txt
│
└── README.md
```

---

## Getting Started

Follow these steps to run the application locally.

### Prerequisites

Make sure you have the following installed:

- Python 3
- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/eniya81/CONTENT-CREATOR-ANALYTICS.git

cd CONTENT-CREATOR-ANALYTICS
```

### 2. Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it:

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the `backend` directory:

```env
DATABASE_URL=your_postgresql_connection_string
YOUTUBE_API_KEY=your_youtube_api_key
```

Replace the placeholder values with your PostgreSQL connection string and YouTube API key.

Keep your `.env` file private. Do not upload API keys or database credentials to GitHub.

### 4. Run the Backend

Start the FastAPI server using your project's configured ASGI entry point.

For example, if the application instance is available as `app` inside `app/main.py`:

```bash
uvicorn app.main:app --reload
```

### 5. Set Up the Frontend

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal to access CreatorIQ.

---

## API Reference

CreatorIQ uses FastAPI for backend API development.

Once the backend is running, interactive API documentation is available through Swagger UI:

```text
http://127.0.0.1:8000/docs
```

### YouTube Synchronization

**Endpoint:**

```http
POST /social/youtube/sync
```

**Example request body:**

```json
{
  "video_id": "YOUR_YOUTUBE_VIDEO_ID",
  "creator_id": 1
}
```

This endpoint retrieves the video's public statistics and creates a new content record or updates an existing one in PostgreSQL.

---

## Roadmap

Some improvements planned for future development:

- Integration with additional official social media APIs.
- Scheduled and automated data synchronization.
- More detailed audience insights.
- Improved revenue and sponsorship analytics.
- Customizable analytics reports.

---

## Author

**Eniya Kasilingam**

GitHub: [@eniya81](https://github.com/eniya81)


*Built as part of the Infosys Springboard Internship 7.0 (B2).*

<img width="1851" height="910" alt="image" src="https://github.com/user-attachments/assets/e98617be-b211-4f4c-b15f-8c9bf38cc021" />
Fig 1: Overall content analysis dashboard
<img width="1856" height="925" alt="image" src="https://github.com/user-attachments/assets/3b1ed903-5f8f-459a-917a-f07b087ed923" />
Fig 2: Report generating page
<img width="738" height="868" alt="image" src="https://github.com/user-attachments/assets/d720a297-1d13-4a28-a126-16c5e64e68ca" />
Fig 3: Downloaded report of a creator
<img width="1781" height="890" alt="image" src="https://github.com/user-attachments/assets/11d1b90e-a87c-4aca-8a64-4d96f195bd11" />
Fig 4: Fastapi-backend fetching the data



