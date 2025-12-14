# Backend Structure

The Servix backend is responsible for handling business logic, authentication,
data persistence, and communication with the frontend.

It is built using Node.js and Express following a modular and layered structure.

## Backend Responsibilities

- Handle REST API requests
- Authenticate and authorize users
- Apply business rules
- Interact with the database
- Provide secure data access
- Send real-time updates

## Main Technologies

- Node.js
- Express.js
- MySQL
- JWT Authentication
- WebSockets / Pusher

## Folder Structure (Simplified)

```text
backend/
├── controllers/
├── routes/
├── services/
├── models/
├── middleware/
├── config/
├── utils/
└── server.js
