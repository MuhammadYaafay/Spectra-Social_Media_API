# Spectra: Social Media API

REST API for the Spectra social media app, built with Node.js, Express and MongoDB (Mongoose).

The full project (API, React client and Socket.IO chat server) lives in [Spectra-Social_Media_Application](https://github.com/MuhammadYaafay/Spectra-Social_Media_Application). This repository holds the API on its own.

## Features

- Register and log in (passwords hashed with bcrypt)
- Create, update, delete and like posts, with a follower-based timeline
- User profiles, follow and unfollow, friends list
- Conversations and messages for real-time chat (Socket.IO runs in a separate server)
- Image upload with Multer; Helmet and Morgan middleware

## Tech stack

Node.js, Express 4, MongoDB, Mongoose, bcrypt, Multer, Helmet, Morgan.

## Run it locally

Prerequisites: Node.js 18+ and a MongoDB database (local or Atlas free tier).

```bash
git clone https://github.com/MuhammadYaafay/Spectra-Social_Media_API.git
cd Spectra-Social_Media_API
npm install
cp .env.example .env    # set MONGO_URL to your own database
npm start
```

The API listens on http://localhost:8800.

## Environment variables

| Variable | Purpose |
|---|---|
| `MONGO_URL` | Your MongoDB connection string |

## Endpoints

All under `/api`: `auth` (register, login), `users`, `posts`, plus `POST /api/upload`.

## Known limitations

Login does not issue tokens yet, so routes are not protected. JWT auth is a planned improvement.
