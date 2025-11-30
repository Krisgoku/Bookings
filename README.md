# Online Appointment Scheduling and Bookings Platform

This is a multi-tenant web application for online appointment scheduling and bookings, similar to Zoho Bookings.

## Project Structure

This project is a monorepo managed with pnpm workspaces.

- `packages/api`: The Spring Boot backend application.
- `packages/web`: The Next.js frontend application.

## Prerequisites

- Java 17 or later
- Maven
- Node.js and pnpm

## Getting Started

### Backend (Spring Boot)

1.  **Navigate to the API directory:**
    ```bash
    cd packages/api
    ```

2.  **Run the application:**
    ```bash
    mvn spring-boot:run
    ```

The backend server will start on port 8080. It uses an in-memory H2 database for development, which can be accessed at `http://localhost:8080/h2-console`.

### Frontend (Next.js)

1.  **Navigate to the web directory:**
    ```bash
    cd packages/web
    ```

2.  **Install dependencies:**
    ```bash
    pnpm install
    ```

3.  **Run the development server:**
    ```bash
    pnpm dev
    ```

The frontend development server will start on port 3000. Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## Development Environment Notes

During development, we encountered some persistent, environment-specific issues with the Node.js-based tooling (`ts-node`, `nodemon`, `tsc-watch`, and `next dev`). The provided instructions represent the most stable way to run the applications in the development environment.
