# RA2311033010022

Backend track submission - Campus Hiring Evaluation

## Project Structure
├── logging_middleware/ # Reusable logging package
├── vehicle_maintenance_scheduler/ # Main backend service (Port 3001)
├── notification_app_be/ # Notification service (Port 3002)
└── notification_system_design.md



## What's Inside

### 1. Logging Middleware
A reusable logging package that sends logs to the test server API. It handles:
- Authentication token management
- Log level validation (debug, info, warn, error, fatal)
- Package categorization (controller, service, route, etc.)

**Usage:**
``javascript
const { logger } = require('../logging_middleware');

await logger.info('backend', 'controller', 'User created successfully');
await logger.error('backend', 'db', 'Connection failed')

2. Vehicle Maintenance Scheduler
REST API for scheduling and managing vehicle maintenance.
Endpoints:
POST /api/maintenance/schedule - Create a new maintenance schedule
GET /api/maintenance/schedule/:vehicleId - Get schedules for a vehicle
GET /api/maintenance/schedules - Get all schedules
PUT /api/maintenance/schedule/:id - Update a schedule
DELETE /api/maintenance/schedule/:id - Cancel a schedule
GET /health - Health check
Features:
Cron job integration for automated reminders
In-memory storage (can be swapped with a database)
Full logging integration
3. Notification App Backend
Service for sending and managing notifications.
Endpoints:
POST /api/notifications/send - Send a notification
GET /api/notifications/history - Get all notifications
GET /api/notifications/:userId - Get user-specific notifications
PUT /api/notifications/:id/read - Mark as read
Setup
Install dependencies:

cd logging_middleware
npm install

cd ../vehicle_maintenance_scheduler
npm install

cd ../notification_app_be
npm install

