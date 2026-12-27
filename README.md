# NAJM — Football Learning Demo

A standalone, offline portfolio demonstration based on the scope of Ibrahim Adel's private project. The demo is newly implemented and uses fictional data; it is not a copy of the production repository.

## Try the demo

Open `index.html` in a modern browser. No dependencies, keys or accounts are needed.

## Demonstrated workflow

Explore ten learning levels, sequential unlocks, sample lesson completion, a quiz and simulated points and parent progress panel.

## Original project stack

Next.js, PostgreSQL and Prisma.

## Demo architecture

```mermaid
flowchart LR
  UI[Browser interface] --> State[In-memory state]
  State --> Rules[Demo workflow rules]
  Rules --> UI
```

## Scope and privacy

No real learner records, production database, real video/audio assets, real transfer or recovery codes, or admin login. No confidential configuration, Git history, customer data or production credentials are included. Refreshing the page resets the demo.
