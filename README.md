# Sidekicks Shoe Store

A full-stack online shoe store built with **React** and an **Express + SQL Server** backend.
Customers can browse shoes, add them to a cart and place an order, and they get an email confirmation.
The store owner is emailed whenever someone sends a message through the contact form.

## Features

- **Pages:** Home, Shop, Cart, About and Contact (React Router)
- **Cart and checkout:** orders are saved to SQL Server, and the customer gets a confirmation email
- **Contact form:** messages are saved to the database and forwarded to the store owner by email
- **Safe queries:** every database write uses parameterized queries

## Tech stack

React 18 · React Router · Express 5 · Microsoft SQL Server (`mssql`) · Nodemailer (Gmail)

## Run it locally

Requires Node.js and a running SQL Server with a `shoestore` database (tables `Orders`, `OrderQuantities` and `Contacts`).

```bash
npm install
cp .env.example .env   # then fill in your own database and Gmail details
node server.js         # API on http://localhost:5000
npm start              # React app on http://localhost:3000
```

For the Gmail settings, use a Gmail **App Password**, not your normal password.
The `.env` file is listed in `.gitignore`, so your credentials are never uploaded.

## Design documents

| Diagram | |
|---|---|
| Use case diagram | [docs/use-case-diagram.jpeg](docs/use-case-diagram.jpeg) |
| Customer purchase sequence | [docs/purchase-sequence-diagram.png](docs/purchase-sequence-diagram.png) |
| Project timeline (Gantt) | [docs/project-gantt-chart.png](docs/project-gantt-chart.png) |

Built as a course project for CMPE 314 at Cyprus International University.
