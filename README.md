# Labour Management System

A MERN-stack web application designed to simplify day-to-day labour and workforce management. The application provides an admin-facing interface to manage worker records, record daily attendance, and calculate wages from attendance data.

## Features and Functionality

- **Worker management:** Add, edit, delete, and search worker records.
- **Attendance tracking:** Record present/absent status for a selected date.
- **Duplicate protection:** Updating attendance for the same worker and date updates the existing record rather than creating another one.
- **Wage calculation:** Calculate payable wages using recorded present days multiplied by each worker's daily wage.
- **Admin dashboard:** View workforce totals, attendance summaries, and wage information.
- **Responsive interface:** Layout adapts to desktop and mobile screens.
- **Database persistence:** Store worker and attendance records in MongoDB.

## Technologies Used

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite 8, CSS |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Other dependencies | bcryptjs, cors, dotenv, jsonwebtoken |
| Development tools | Git, GitHub, npm |

> The repository currently contains the project dependencies, but the server package manifest does not define a `dev` start script. The backend run command below uses Node directly after confirming the actual server entry point.

## Application Architecture

The project follows a client-server architecture:

```text
Browser
  |
  v
React + Vite frontend (client/)
  |
  | HTTP API requests
  v
Express + Node.js backend (server/)
  |
  | Mongoose
  v
MongoDB database
```

- `client/` contains the React/Vite user interface.
- `server/` contains the backend dependencies and server-side application.
- MongoDB stores worker and attendance records.

## Project Structure

```text
Labour-Management-System/
├── client/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
├── server/
│   └── package.json
├── docs/
│   └── screenshots/
│       ├── dashboard.jpg
│       └── mongodb-atlas.jpg
├── .gitignore
└── README.md
```

## Setup and Installation

### Prerequisites

- Node.js and npm
- MongoDB local instance or MongoDB Atlas connection string
- Git

### 1. Clone the repository

```bash
git clone https://github.com/mryasharma/Labour-Management-System.git
cd Labour-Management-System
```

### 2. Install frontend dependencies

```bash
cd client
npm install
```

### 3. Configure backend environment

Open a separate terminal and move to the backend directory:

```bash
cd server
npm install
```

Create `server/.env` with your own database configuration:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=replace_with_a_long_random_secret
```

Do not commit `.env` files or expose database credentials and secrets.

## Running the Application

### Frontend

From the `client/` directory:

```bash
npm run dev
```

Open the local URL printed by Vite (commonly `http://localhost:5173`).

### Backend

The current `server/package.json` does **not** define a `dev` or `start` script. After checking the actual backend entry-point filename in `server/`, run it directly with Node, for example:

```bash
node <server-entry-file>.js
```

Replace the placeholder with the real entry-point filename. Do not assume `npm run dev` works until a backend script is added and tested.

## Wage Calculation

The current documented wage formula is:

```text
Payable Wage = Number of Present Days × Daily Wage
```

Only attendance records marked **Present** contribute to the calculation.

## Screenshots and Demonstration

### Application dashboard

![Labour Management System dashboard](docs/screenshots/dashboard.jpg)

### MongoDB Atlas collections

![MongoDB Atlas collections](docs/screenshots/mongodb-atlas.jpg)

The screenshots above are repository-provided images. They are not a substitute for a live hosted demonstration.

## AI Development Experience (Code0)

Code0 was used as an AI-assisted development tool while building the frontend and backend of this Labour Management System. Overall, the code-generation and implementation support was very good: it helped move the application forward and produced useful results across both sides of the MERN stack.

### Tasks completed with Code0 assistance

| Task | How Code0 helped | User's assessment |
|---|---|---|
| Frontend development | Assisted with building the React-based interface and dashboard experience. | The generated implementation was helpful and the overall output quality was good. |
| Backend development | Assisted with the Node.js/Express backend and application-side functionality. | Code0 handled the development work well and helped speed up implementation. |
| Frontend-backend integration | Supported work across the client and server parts of the application. | Having assistance across both layers was useful for developing the full-stack project. |

### What worked well

- Code0 provided strong assistance with both frontend and backend development.
- Its implementation output was useful and helped make progress on the project.
- Being able to work on the full-stack application with one coding assistant was valuable.

### Challenges and improvement opportunities

- **Repository connection:** Connecting the project/workspace to Code0 was difficult at times and could interrupt the workflow.
- **Time-consuming setup and connection:** Getting connected and ready to work took longer than expected, reducing the time saved by AI assistance.
- **Panel user interface:** The Code0 panel UI could be clearer and easier to navigate, especially during project connection and ongoing development.

### Overall experience

My overall experience with Code0 was positive in terms of development assistance and code output. It performed well when helping with frontend and backend implementation. The biggest drawbacks were the difficulty and time involved in connecting the project, along with opportunities to improve the panel UI. A smoother connection flow, clearer connection status, and a more intuitive panel would make the experience significantly better.

*This section records my qualitative experience. Exact prompts, session screenshots, and tool-generated change logs are not included here, so no unverified prompt text or test results are claimed.*

## Testing and Verification

The project documentation records the following checks during development:

- Frontend production build.
- Backend JavaScript syntax checks.
- API and MongoDB connection verification.
- Manual checks of worker management and attendance workflows.
- Dashboard checks for attendance and wage summaries.

The repository currently does not include test logs or a CI report for these checks. Treat them as development-record statements until reproducible logs or screenshots are committed.

## Current Scope and Limitations

- The current version is described as an admin-focused MVP; authentication and role-based access control are not included in the documented scope.
- Payroll is based on recorded present days; configurable pay periods and date-range payroll reports are not included.
- Attendance must be recorded to be reflected in wage calculations.
- The backend start script and entry-point command should be confirmed and documented before deployment.

## Future Improvements

- Admin login and role-based permissions.
- Payroll periods, payslips, and downloadable reports.
- Attendance reports with date filters.
- Export worker and payroll data to CSV or Excel.
- Production deployment with secure environment configuration.

## Author

**Yash Sharma**

GitHub: [@mryasharma](https://github.com/mryasharma)

---

Built as a practical workforce and labour management solution using the MERN stack.
