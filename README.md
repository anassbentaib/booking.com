# Accommodation Booking Platform

A full-stack, Booking.com-inspired project for finding a place to stay, making and managing reservations, and listing properties as a host.

## Features

- Browse accommodations by destination and property type, and view property details and availability.
- Create an account, sign in, and save listings to favorites.
- Choose stay dates, see the total price, and create or cancel reservations.
- Create accommodation listings and manage them from the host's properties page.

## Project structure

| Directory | Stack |
| --- | --- |
| [`booking-project/`](booking-project/) | React, TypeScript, Vite, Redux Toolkit, and RTK Query |
| [`booking-backend/`](booking-backend/) | Java 17, Spring Boot, Spring Security, Spring Data JPA, Maven, and PostgreSQL |

## Run locally

Install Git, Node.js with npm, Java 17, and PostgreSQL. The backend includes a Maven wrapper.

```sh
git clone https://github.com/anassbentaib/booking.com.git
cd booking.com
```

### 1. Start the API

Create a local PostgreSQL database named `booking` and use a PostgreSQL account with access to that database. Replace the example username and password below with your local credentials.

```sh
cd booking-backend
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/booking
export SPRING_DATASOURCE_USERNAME=your_local_username
export SPRING_DATASOURCE_PASSWORD=your_local_password
sh ./mvnw spring-boot:run
```

The API runs at `http://localhost:8080`.

### 2. Start the frontend

In a new terminal, open the `booking-project` directory. Create a `.env.local` file there with the API base URL used by RTK Query.

```dotenv
VITE_APP_BASE_URL=http://localhost:8080
```

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite, typically `http://localhost:5173`.

## Frontend checks

Run these from `booking-project/`.

```sh
npm run lint
npm run build
```
