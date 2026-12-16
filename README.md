# Restaurant reservation API

A REST and real-time API for booking restaurant tables: it controls how many covers a slot can take, verifies the guest's phone with an OTP, and pushes reservation changes to connected clients over WebSockets. NestJS, PostgreSQL, Redis.

This repository is my fork of [MohamedMedan1/restaurant-reservation-api](https://github.com/MohamedMedan1/restaurant-reservation-api), where I worked on the API with the team that built it. Three commits are mine:

- [Categories module](https://github.com/Ramymohamed1/restaurant-reservation-api/commit/c25af441) (`feat: implement categories module`): a full NestJS categories module (entity, DTOs, service, controller) wired into the app, with the Cloudinary upload setup it needs.
- [Reservation update, delete and real-time notifications](https://github.com/Ramymohamed1/restaurant-reservation-api/commit/7fa35638) (`feat: implement reservation update, delete, and real-time gateway notifications`): PATCH and DELETE endpoints on reservations, and the WebSocket gateway emitting update and delete events to connected clients.
- [Time slot and availability fix](https://github.com/Ramymohamed1/restaurant-reservation-api/commit/4cb843dc) (`fix time slot and reservation availability logic`): corrected slot generation and the availability check so already booked slots are excluded.

## Stack

NestJS and TypeScript, PostgreSQL through TypeORM, Redis for capacity control, Socket.IO for live updates, Twilio for the phone OTP, Cloudinary for image uploads.

## Run it locally

```bash
npm install
npm run start:dev        # watch mode
npm run start:prod       # production
```

Tests:

```bash
npm run test             # unit
npm run test:e2e         # end to end
npm run test:cov         # coverage
```

The project follows the standard [NestJS](https://docs.nestjs.com) layout; configuration comes from the environment, and the database and Redis must be reachable before the app starts.

## Licence

MIT, inherited from the upstream project.
