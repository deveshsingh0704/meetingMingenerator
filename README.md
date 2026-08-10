# MeetMind

**MeetMind** turns meeting recordings and transcripts into clear, editable meeting minutes. Sign in with Firebase, upload a source file, and MeetMind transcribes or extracts the text, uses Groq-powered AI to draft Markdown minutes, and keeps the result available in your workspace.

## What it does

- Accepts **MP3**, **WAV**, **TXT**, and **PDF** meeting sources (up to 50 MB).
- Transcribes audio with Groq Whisper and extracts text from PDFs.
- Generates Markdown minutes with a summary, discussion points, action items, and decisions.
- Stores uploaded files in Firebase Storage and meeting records in Cloud Firestore.
- Uses Firebase Authentication to keep meetings scoped to their owner.
- Lets users browse and search past meetings, edit generated minutes, and export them as PDF or TXT (or open a prefilled email draft).
- Includes a workspace member directory with invitation records, role and removal controls, plus profile display-name updates.

> The upload component currently displays DOCX as an option, but the backend only processes audio, TXT, and PDF files. DOCX uploads will be rejected by the API.

> Workspace invitations are stored as member records; the current backend does not send invitation emails.

## Architecture

```text
Next.js frontend (localhost:3000)
  └─ Firebase Authentication → Firebase ID token
       └─ Express API (localhost:8080/api/v1)
            ├─ Firebase Admin: token verification, Firestore, Storage
            └─ Groq OpenAI-compatible API: transcription + minutes generation
```

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS, React Query |
| Backend | Node.js, Express 5, Firebase Admin SDK, Multer |
| AI | Groq (`whisper-large-v3` and `llama-3.3-70b-versatile`) via the OpenAI SDK |
| Platform services | Firebase Authentication, Cloud Firestore, Cloud Storage |
| Exports | jsPDF |

## Getting started

### Prerequisites

- Node.js 20+ and npm
- A Firebase project with **Authentication**, **Cloud Firestore**, and **Cloud Storage** enabled
- A Firebase service-account JSON key for the backend
- A Groq API key

### 1. Install dependencies

```bash
cd frontend
npm install

cd ../backend
npm install
```

### 2. Configure the frontend

Create `frontend/.env.local` (or populate `frontend/.env`) with the Firebase web-app configuration and local API URL:

```env
NEXT_PUBLIC_API_URL=http://localhost:8080/api/v1

NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
```

### 3. Configure the backend

Create `backend/.env`. Keep the service-account JSON file outside version control; `FIREBASE_SERVICE_ACCOUNT` is resolved relative to the `backend` directory.

```env
NODE_ENV=development
PORT=8080
CLIENT_URL=http://localhost:3000

FIREBASE_SERVICE_ACCOUNT=./path/to/firebase-service-account.json
FIREBASE_STORAGE_BUCKET=your_project.firebasestorage.app
GROQ_API_KEY=your_groq_api_key
```

For deployed clients, set `CLIENT_URL` to a comma-separated allow-list of frontend origins.

### 4. Start the app

In separate terminals:

```bash
# Terminal 1
cd backend
npm run dev
```

```bash
# Terminal 2
cd frontend
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Create an account or sign in through Firebase, then create a meeting and upload a source file.

## Available scripts

| Location | Command | Purpose |
| --- | --- | --- |
| `frontend` | `npm run dev` | Run the Next.js development server |
| `frontend` | `npm run build` | Create a production build |
| `frontend` | `npm run start` | Serve the production build |
| `frontend` | `npm run lint` | Lint frontend code |
| `backend` | `npm run dev` | Run Express with Nodemon |
| `backend` | `npm start` | Run Express in production mode |
| `backend` | `npm run lint` | Lint backend code |

## API overview

All routes are prefixed with `/api/v1`. Apart from health, each endpoint requires a Firebase ID token:

```http
Authorization: Bearer <firebase-id-token>
```

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/health` | API health check |
| `GET` | `/meetings` | List the current user’s meetings |
| `GET` | `/meetings/:id` | Get an owned meeting, transcript, and minutes |
| `POST` | `/meetings` | Upload a multipart meeting source and generate minutes |
| `PATCH` | `/meetings/:id` | Update a meeting’s `minutes` field |
| `GET` | `/workspace/members` | List workspace members for the current user |
| `POST` | `/workspace/invite` | Add a workspace member record |
| `PATCH` | `/workspace/members/:id` | Update a member role |
| `DELETE` | `/workspace/members/:id` | Remove a member |
| `PATCH` | `/user/profile` | Update the authenticated user’s display name |

### Generate-minutes request

`POST /meetings` accepts `multipart/form-data`:

| Field | Required | Description |
| --- | --- | --- |
| `file` | Yes | MP3, WAV, TXT, or PDF source file (50 MB max) |
| `title` | Yes | Meeting title |
| `date` | Yes | Meeting date/time |
| `participants` | No | JSON array of participant names |
| `agenda` | No | Meeting agenda/context |

## Project layout

```text
.
├── frontend/                 # Next.js application
│   └── src/
│       ├── app/              # Pages: auth, dashboard, create, minutes, workspace, settings
│       ├── components/       # UI, upload, export, and layout components
│       ├── context/          # Firebase auth and theme providers
│       ├── hooks/            # React Query data hooks
│       └── lib/              # Firebase client and API helpers
└── backend/                  # Express API
    └── src/
        ├── config/           # Environment and Firebase Admin setup
        ├── controllers/      # Meeting, workspace, and profile behavior
        ├── middlewares/      # Authentication and error handling
        └── routes/           # Versioned API routes
```

## Security notes

- Never commit Firebase service-account files, `.env` files, or API keys.
- The API uses Firebase Admin to verify bearer tokens and checks ownership before returning or updating meetings and workspace records.
- Express enables Helmet, compression, CORS with configured origins, and a 300-request-per-15-minute API rate limit.
- Uploaded files are made publicly readable by the current implementation. Use appropriate Firebase Storage rules and review whether public object URLs are suitable before production use.

## Deployment checklist

1. Configure the same Firebase project for the web client and the backend Admin SDK.
2. Add the production frontend URL to `CLIENT_URL` and Firebase Authentication’s authorized domains.
3. Set `NEXT_PUBLIC_API_URL` to the deployed backend’s `/api/v1` URL.
4. Provide `FIREBASE_SERVICE_ACCOUNT`, `FIREBASE_STORAGE_BUCKET`, and `GROQ_API_KEY` as secure backend environment variables.
5. Build the frontend with `npm run build`, then run it with `npm run start`; run the backend with `npm start`.

## License

This repository declares the MIT license in the backend package metadata. Add a root `LICENSE` file if you intend to distribute the project under that license.
