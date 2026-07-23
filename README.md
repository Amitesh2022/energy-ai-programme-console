# Energy AI Programme Console

## One-sentence benefit

Energy AI Programme Console helps energy organisations move useful AI ideas from proposal to safe, measured delivery.

## Live demo

[Watch the verified product walkthrough](docs/demo.webm).

## Screenshots

![Energy AI Programme Console overview](docs/screenshot.png)

## Main features

- See energy AI use cases and their current stage.
- Search by use case, owner or status.
- Add a new idea to the delivery pipeline.
- Move work through review and approval.
- Highlight high-priority work.
- Review programme outcomes in a separate section.

## Technology used

Angular powers the browser application. Java and Spring Boot provide the shared programme service.

## Installation instructions

Install Java 21 or newer, Maven, Node.js and npm. Start the Java service with `cd backend && mvn spring-boot:run`. In another terminal run `npm ci && npm start`, then open the local address shown on screen.

## Commercial licensing/contact

This portfolio demonstration is not offered under an open-source licence. Contact Amitesh2022 through GitHub to discuss business use or a commercial licence.

## Business problem and users

Energy organisations may have many promising AI ideas but no shared way to review risks, ownership and progress. This product is useful for grid operators, energy managers, innovation teams and governance reviewers.

## Key workflows

Users can review the delivery board, find a use case, add a new proposal and move it forward as experts complete their review.

## Angular highlights

Angular keeps the programme view fast and consistent. It uses clear sections, safe data handling, immediate updates, efficient screen refreshes and automated component checks.

## Java backend highlights

The Spring Boot service lists, searches, creates and updates energy AI use cases. It checks incoming information, returns clear errors, provides a health check and includes automated Java tests.

## Architecture and state flow

The browser calls the Java service on port 8083. The service checks and stores each proposal, then returns the result so the delivery board refreshes immediately.

## Accessibility and responsive behaviour

The interface uses clear headings, labels, visible progress and keyboard-friendly controls. Tables simplify on smaller screens while important status information stays visible.

## Verification commands

Run `npm test -- --watch=false`, `npm run build` and `cd backend && mvn test package`.

## Project structure

The `src` folder contains the Angular application. The `backend` folder contains the Java service. The `docs` folder contains the verified screenshot and video.

## Tradeoffs

The demonstration keeps sample information in memory and does not control real energy equipment. A production version would need protected storage, live measurements, identity controls and formal safety gates.

## Roadmap

Future work could add benefits tracking, model monitoring, energy forecasts, approval roles, evidence files and connections to grid data services.
