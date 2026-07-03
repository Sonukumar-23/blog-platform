# Marginalia — a blog platform with comments

A full-stack blogging platform: register, log in, publish posts, and comment
on other people's writing. Node/Express REST API backed by SQLite, with a
plain HTML/CSS/JS frontend (no build tools required).

## Stack

- **Backend:** Node.js, Express, SQLite (`better-sqlite3`), JWT auth, bcrypt password hashing
- **Frontend:** Vanilla HTML/CSS/JS single-page app (hash-based routing, `fetch` for API calls) — served as static files by the same Express server, so there's only one process to run
- **Database:** SQLite file (`backend/blog.db`), created automatically on first run

## Project structure

```
blog-platform/
├── backend/
│   ├── server.js          # Express app entry point
│   ├── db.js               # SQLite connection + schema
│   ├── middleware/
│   │   └── auth.js         # JWT verification middleware
│   ├── routes/
│   │   ├── auth.js         # /api/auth/*
│   │   ├── posts.js        # /api/posts/* (+ nested comments)
│   │   └── comments.js     # /api/comments/*
│   ├── package.json
│   └── .env.example
└── frontend/
    ├── index.html
    ├── css/style.css
    └── js/app.js
```

## Setup

Requires Node.js 18+.

```bash
cd backend
npm install
cp .env.example .env
# open .env and set JWT_SECRET to a long random string
npm start
```

The server starts on `http://localhost:5000` and serves **both** the API and
the frontend — just open that URL in your browser. There's nothing to build
or run separately for the frontend.

For development with auto-restart on file changes:

```bash
npm run dev
```

## How authentication works

- Passwords are hashed with bcrypt before being stored — plaintext passwords
  are never saved.
- On register/login, the server returns a JWT. The frontend stores it in
  `localStorage` and sends it as `Authorization: Bearer <token>` on requests
  that need it.
- `middleware/auth.js` verifies the token on protected routes and attaches
  `req.user`. Editing or deleting a post/comment checks that the token's
  user matches the resource's owner (a post's author can also remove
  comments on their own post).

## REST API reference

All endpoints are prefixed with `/api`. Request/response bodies are JSON.

| Method | Endpoint                    | Auth required | Description                          |
|--------|------------------------------|:--:|----------------------------------------|
| POST   | `/auth/register`             |    | Create an account, returns `{ token, user }` |
| POST   | `/auth/login`                |    | Log in, returns `{ token, user }`      |
| GET    | `/auth/me`                   | ✓  | Get the current user                   |
| GET    | `/posts`                     |    | List posts. Query: `page`, `limit`, `q` (search), `author` |
| GET    | `/posts/:id`                 |    | Get a single post                      |
| POST   | `/posts`                     | ✓  | Create a post `{ title, content }`     |
| PUT    | `/posts/:id`                 | ✓  | Update your own post                   |
| DELETE | `/posts/:id`                 | ✓  | Delete your own post (also deletes its comments) |
| GET    | `/posts/:id/comments`        |    | List comments on a post                |
| POST   | `/posts/:id/comments`        | ✓  | Add a comment `{ content }`            |
| PUT    | `/comments/:id`               | ✓  | Edit your own comment                  |
| DELETE | `/comments/:id`               | ✓  | Delete your own comment (or, if you're the post's author, remove any comment on it) |

Errors are returned as `{ "error": "human readable message" }` with an
appropriate HTTP status code (400 validation, 401 auth, 403 forbidden, 404
not found, 409 conflict, 500 server error).

## Data model

```
users      (id, username, email, password_hash, bio, created_at)
posts      (id, user_id → users, title, content, created_at, updated_at)
comments   (id, post_id → posts, user_id → users, content, created_at, updated_at)
```

Foreign keys cascade on delete: removing a post removes its comments;
removing a user removes their posts and comments.

## Extending this project

Ideas if you want to keep building:
- Pagination/infinite scroll on comments, likes/reactions on posts
- Markdown rendering for post content
- Password reset via email
- Roles (admin/moderator) for content moderation
- Move from SQLite to Postgres for production (swap `db.js`, keep the same
  query shapes)
- Add automated tests (e.g. `supertest` against the Express app)
