# Smart Resume Analyzer & Job Matcher

AI-powered application that analyzes resumes and suggests matching job roles with missing skills.

## Features

- 🤖 **AI-Powered Analysis**: Uses OpenAI to analyze resume content
- 📄 **Multi-Format Support**: Upload PDF, DOCX, or TXT files
- 💼 **Job Matching**: Matches your skills with predefined job listings
- 📊 **Skill Visualization**: See your skills categorized by level
- 🔐 **Authentication**: Secure JWT-based authentication

## Tech Stack

- **Frontend**: React.js with Vite
- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **AI**: OpenAI API (GPT-3.5)

## Prerequisites

1. Node.js (v14 or higher)
2. MongoDB (local or Atlas)
3. OpenAI API Key

## Installation

### 1. Backend Setup

```
bash
cd resume-analyzer/backend
npm install
```

### 2. Configure Environment Variables

Create a `.env` file in the `backend` folder:

```
env
MONGO_URI=mongodb://localhost:27017/resume-analyzer
JWT_SECRET=your-secret-key
OPENAI_API_KEY=your-openai-api-key
PORT=5000
```

To get OpenAI API key:
1. Go to https://platform.openai.com/api-keys
2. Create a new API key

### 3. Frontend Setup

```
bash
cd resume-analyzer/frontend
npm install
```

## Running the Application

### Start MongoDB (if local)

```
bash
mongod
```

### Start Backend

```
bash
cd resume-analyzer/backend
npm start
```

The backend will run on http://localhost:5000

### Start Frontend

```
bash
cd resume-analyzer/frontend
npm run dev
```

The frontend will run on http://localhost:3000

### Seed Sample Jobs (Optional)

After registering, you can seed sample jobs:

```
bash
curl -X POST http://localhost:5000/api/jobs/seed
```

## Usage

1. Open http://localhost:3000 in your browser
2. Register a new account
3. Login with your credentials
4. Upload your resume (PDF, DOCX, or TXT)
5. Wait for AI analysis
6. View your skills, experience, and job matches

## API Endpoints

- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user
- `POST /api/analyze/upload` - Upload resume
- `POST /api/analyze/analyze/:id` - Analyze resume
- `GET /api/analyze/my-resume` - Get user's resume
- `GET /api/jobs` - Get all jobs
- `POST /api/jobs/seed` - Seed sample jobs

## Project Structure

```
resume-analyzer/
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   ├── Resume.js
│   │   └── Job.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── analyze.js
│   │   └── jobs.js
│   ├── server.js
│   ├── package.json
│   └── .env
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
└── README.md
```

## License

ISC
