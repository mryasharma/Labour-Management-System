# Labour Management System

A MERN-stack web application designed to simplify day-to-day labour and workforce management. It provides an admin dashboard to manage workers, record daily attendance, and calculate wages based on attendance records.

## Features

- **Worker Management:** Add, edit, delete, and search worker records.
- **Attendance Tracking:** Mark workers as present or absent for a selected date.
- **Duplicate Protection:** Updating a worker's attendance for the same date updates the existing record instead of creating a duplicate.
- **Wage Calculation:** Calculate payable wages using recorded present days and each worker's daily wage.
- **Admin Dashboard:** View workforce totals, attendance summaries, and wage information.
- **Responsive Interface:** Dashboard layout adapts to desktop and mobile screens.
- **Data Persistence:** Store worker and attendance records in MongoDB.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Development Tools | Git, GitHub, Code0 AI IDE |

## Project Structure

```text
Labour-Management-System/
├── client/              # React frontend
├── server/              # Express backend and API
├── docs/
│   └── screenshots/     # Development evidence screenshots
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB database (local MongoDB or MongoDB Atlas)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/mryasharma/Labour-Management-System.git
cd Labour-Management-System
```

### 2. Configure the backend

```bash
cd server
npm install
```

Create a `.env` file inside the `server` directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
```

Use your own MongoDB connection string. Do not commit the `.env` file or expose database credentials.

Start the backend:

```bash
npm run dev
```

### 3. Start the frontend

Open another terminal:

```bash
cd client
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

## Wage Calculation

The payable wage is calculated from the number of attendance records marked **Present** multiplied by the worker's daily wage.

```text
Payable Wage = Present Days × Daily Wage
```

Only recorded present days are included in this calculation.

## Screenshots

### Application Dashboard

The dashboard screenshot shows the Labour Management System interface, including worker count, daily attendance, and wage summary.

![Labour Management System dashboard](docs/screenshots/dashboard.png)

### MongoDB Atlas Database

The MongoDB Atlas screenshot shows the `labour_management` database with the `workers` and `attendances` collections, confirming that application records are stored in MongoDB.

![MongoDB Atlas collections](docs/screenshots/mongodb-atlas.png)

## Development Evidence

The following screenshots document the local development and implementation process. They are supporting evidence, not screenshots of the finished application interface.

### Frontend Development Server

Vite started successfully and reported the local development URL.

![Vite development server running](docs/screenshots/vite-server.png)

### Code0-Assisted Implementation and Verification

The development assistant summary records the implemented MVP features, successful frontend production build, backend syntax checks, local run commands, and current scope limitations.

![Code0 implementation and verification summary](docs/screenshots/codex-implementation.png)

## Code0 AI IDE Usage

Code0 AI IDE by Frigga Labs was used as a development assistant during implementation.

| Activity | Use | Verification / Outcome |
|---|---|---|
| UI implementation | Assisted with the dashboard layout and responsive styling. | Reviewed the dashboard in the browser. |
| Feature implementation | Assisted with worker management and attendance workflows. | Tested adding and managing worker and attendance records. |
| Backend integration | Assisted with API and MongoDB integration. | Verified that the backend connected to MongoDB and the application loaded data. |
| Debugging | Assisted with resolving implementation and runtime issues. | Ran the frontend production build and backend syntax checks. |

AI-generated suggestions were reviewed and tested during development; Code0 was used as an assistant, not as a substitute for verification.

## Testing

The project was checked during development through:

- Frontend production build.
- Backend JavaScript syntax checks.
- API and MongoDB connection verification.
- Manual checks of worker management and attendance workflows.
- Dashboard verification, including attendance and wage summaries.

## Current Scope and Limitations

- The current version is an admin-focused MVP; authentication and role-based access control are not included.
- Payroll is based on all recorded present days; configurable pay periods and date-range payroll reports are not included.
- Attendance must be recorded to be reflected in the wage calculation.

## Future Improvements

- Admin login and role-based permissions.
- Payroll periods, payslips, and downloadable reports.
- Attendance reports with date filters.
- Export worker and payroll data to CSV or Excel.
- Deployment with production environment configuration.

## Author

**Yash Sharma**

GitHub: [@mryasharma](https://github.com/mryasharma)

---

Built as a practical workforce and labour management solution using the MERN stack.
