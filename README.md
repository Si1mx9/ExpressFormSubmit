# ExpressformApp

A simple Express.js CRUD application for managing users, built with EJS templates and express-validator.

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express 5
- **Template Engine:** EJS
- **Validation:** express-validator
- **Storage:** In-memory (resets on restart)

## Setup

```bash
npm install
npm run dev
```

The app runs on `http://localhost:3000` by default (configurable via `PORT` environment variable).

## Routes

| Method | Path                | Description       |
|--------|---------------------|-------------------|
| GET    | `/`                 | List all users    |
| GET    | `/search`           | Search users      |
| GET    | `/create`           | Show create form  |
| POST   | `/create`           | Create a user     |
| GET    | `/:id/update`       | Show update form  |
| POST   | `/:id/update`       | Update a user     |
| POST   | `/:id/delete`       | Delete a user     |

## User Fields

- `firstName` (required, letters, 1-10 chars)
- `lastName` (required, letters, 1-10 chars)
- `email` (required, valid email)
- `age` (optional, 18-120)
- `bio` (optional, max 200 chars)

## Form Validation

All create and update forms are validated server-side with [express-validator](https://express-validator.github.io/):

- **firstName / lastName** – validated with `isAlpha` and `isLength` (1–10 characters). Must contain only letters.
- **email** – validated with `isEmail`. Must be a properly formatted email address.
- **age** – optional (`values: "falsy"`). Validated with `isInt` (18–120) when provided.
- **bio** – optional (`values: "falsy"`). Validated with `isLength` (max 200 characters) when provided.

Validation errors are rendered back to the form with field values preserved for re-entry.
