# ParkEase – Parking Management System

ParkEase is a web-based parking management system. It helps parking staff manage vehicle entry and exit, parking tickets, worker attendance, and parking records. Administrators can monitor the parking facility and manage workers.

This guide explains how to start the project and how to use its main features.

## 1. Technologies used

| Technology | Where it is used |
|---|---|
| React 18 | Builds the frontend screens and user interface |
| JavaScript | Handles frontend actions and communication with the backend |
| Vite | Runs the frontend development server and builds the frontend |
| Bootstrap 5 | Helps with layout and responsive styling |
| CSS | Custom design and styling |
| Lucide React | Icons used in the interface |
| Java 21 | Backend programming language |
| Spring Boot 3 | Provides the backend and REST API |
| Spring JDBC | Connects the backend to the database |
| MySQL 8 | Stores users, workers, parking spaces, shifts, and parking sessions |
| Maven | Builds and runs the Java backend |

## 2. What you need before starting

Install the following software:

- **Java JDK 21 or newer**
- **Maven 3.9 or newer**
- **Node.js 20 or newer** (includes npm)
- **MySQL 8**
- An editor such as IntelliJ IDEA or VS Code
- MySQL Workbench is recommended for managing the database

## 3. Project folder structure

```text
demo 2.0/
├── backend/       # Java and Spring Boot application
├── frontend/      # React user interface
├── database/      # SQL scripts for creating/updating the database
└── README.md      # Project instructions
```

## 4. Set up the database

1. Open MySQL Workbench and connect to your MySQL server.
2. Open and execute `database/schema.sql`. This creates the `parking_lot_db23` database, the main tables, three demo worker profiles, and 20 parking spaces.
3. Execute `database/auth_migration.sql` once. This creates the login accounts.
4. Execute `database/registration_migration.sql` once. This adds the fields used for worker registration and approval.

**Important:** Run these scripts in the order above for a new database. Do not run the migration scripts repeatedly. If you already have a ParkEase database, back it up first and follow the comments inside the SQL migration files. Do not run `schema.sql` over an existing production database without checking it first.

## 5. Configure the database connection

The backend connection settings are in:

`backend/src/main/resources/application.properties`

The default database URL uses MySQL port `6969` and database name `parking_lot_db23`:

```properties
spring.datasource.url=jdbc:mysql://localhost:6969/parking_lot_db23?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD
```

Replace `YOUR_MYSQL_PASSWORD` with your local MySQL password. If your MySQL server uses port `3306`, change `6969` in the URL to `3306`.

Keep your real database password private. Do not commit it to GitHub or share it in the README.

## 6. Start the backend

The backend must be running before you use the frontend.

1. Open a terminal.
2. Go to the backend folder:

```bash
cd backend
```

3. Start Spring Boot:

```bash
mvn spring-boot:run
```

The backend API should now be available at:

`http://localhost:8080`

Keep this terminal open while using ParkEase.

## 7. Start the frontend

Open a **second terminal** (leave the backend running).

1. Go to the frontend folder:

```bash
cd frontend
```

2. Install the frontend packages:

```bash
npm install
```

On Windows PowerShell, if `npm install` is blocked by the execution policy, use:

```powershell
npm.cmd install
```

3. Start the frontend:

```bash
npm run dev
```

On Windows PowerShell, you can also use:

```powershell
npm.cmd run dev
```

4. Open the local address shown in the terminal. It is normally:

`http://localhost:5173`

You should now see the ParkEase login page.

## 8. Log in for the first time

The authentication SQL script creates these demo accounts:

| Account | Username | Initial password |
|---|---|---|
| Administrator | `admin` | `Admin@12345` |
| Worker 1 | `worker1` | `Worker@12345` |
| Worker 2 | `worker2` | `Worker@12345` |
| Worker 3 | `worker3` | `Worker@12345` |

Use one of these accounts to explore the system. Change the initial passwords before using the application outside a local demonstration.

Workers can also select **Create an account** on the login page. New worker registrations need administrator approval before the worker can log in. Administrator accounts cannot be created through public registration.

## 9. How to use ParkEase

### A. Worker workspace

Log in with a worker account.

**Start your shift**
1. Open **My attendance**.
2. Select **Start shift** when you begin working.
3. Select **End shift** when you finish. Your working time is recorded.

**Register a vehicle**
1. Open **Parking operations**.
2. Enter the vehicle registration/number plate.
3. Choose the vehicle type (car, motorcycle, or van).
4. Submit the entry.
5. ParkEase assigns an available parking space and creates a ticket.
6. Use the print option to print the customer ticket. Give the ticket to the customer.

**Process a vehicle exit**
1. Ask the customer for their ticket code.
2. Enter the code in the ticket search area.
3. Review the parking details and calculated fee.
4. Select the payment method: **Cash** or **Card**.
5. Confirm the checkout. The parking session closes and the space becomes available again.

The system records which worker handled the vehicle entry and which worker handled the exit.

### B. Administrator workspace

Log in with the administrator account. The administrator can use these sections:

- **Overview:** View parking occupancy, available spaces, active vehicles, and revenue information.
- **Workers:** View worker information and work status, including ON DUTY, OFF DUTY, or DEACTIVATED.
- **Access management:** Review new worker registrations and approve or reject them. Create additional administrator accounts.
- **Reports & analytics:** View performance and activity for a selected date range.
- **Parking history:** Search and review previous parking sessions.

The dashboard refreshes automatically at regular intervals. You can also use the refresh control to update the information manually.

### C. Customer

Customers do not need an account. The worker creates and prints a ticket when the vehicle enters. The customer keeps the ticket and gives its code to the worker when leaving.

## 10. Parking charges

The current rates are configured in `backend/src/main/java/com/parkease/ParkingService.java`:

| Vehicle type | Rate |
|---|---:|
| Car | €3.00 per started hour |
| Motorcycle | €1.50 per started hour |
| Van | €4.00 per started hour |

A started hour is charged as a full hour, with a minimum charge of one hour. For example, a stay of 1 hour and 10 minutes is charged for 2 hours.

The application records whether the worker selected cash or card. It does **not** connect to a real card terminal or payment gateway.

## 11. Common problems

| Problem | What to check |
|---|---|
| Frontend cannot connect to backend | Make sure Spring Boot is running on port `8080`. |
| Database connection error | Check that MySQL is running, the database exists, and the port, username, and password in `application.properties` are correct. |
| Login does not work | Check that `auth_migration.sql` and `registration_migration.sql` were executed and that the account is approved. |
| A worker cannot log in after registration | An administrator must approve the registration in **Access management**. |
| Frontend packages are missing | Run `npm install` (or `npm.cmd install` in PowerShell) inside `frontend`. |
| Port is already in use | Stop the other application using that port, or configure a different port. |

## 12. Useful notes

- Keep both the backend and frontend terminals running while using the application.
- The backend runs on port `8080`; the frontend normally runs on port `5173`.
- The default MySQL port configured in this project is `6969`.
- Login sessions are stored in backend memory and expire after 12 hours. Restarting the backend logs users out.
- The ticket print view loads its QR image from an online QR image service, so an internet connection is needed for the QR image. The ticket code is also printed as text.
- This project is intended as a local/demo application. Change demo passwords and secure database credentials before any real deployment.

---

**ParkEase – Simple parking management for administrators and workers.**
