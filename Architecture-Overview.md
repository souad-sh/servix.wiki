# Architecture Overview

Servix is built using a modular, scalable SaaS architecture that separates
concerns between frontend, backend, and database layers.

The system follows a client-server model with REST APIs and real-time
communication.

## High-Level Architecture

- **Frontend**: React-based web application and driver PWA
- **Backend**: Node.js and Express REST API
- **Database**: MySQL relational database
- **Authentication**: JWT-based authentication
- **Real-time**: WebSockets / Pusher for live updates

## Architecture Principles

- Separation of concerns
- Scalability and modularity
- Secure communication
- Multi-tenant SaaS design

## Request Flow (Simplified)

1. User interacts with the frontend
2. Frontend sends HTTP request to backend API
3. Backend validates JWT token
4. Backend processes business logic
5. Backend reads/writes data from MySQL
6. Response is sent back to frontend
