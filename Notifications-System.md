# Notifications System
The Notifications module allows the system to send important updates or alerts to users based on roles or actions. This ensures real-time communication for critical actions like campaign approvals, new donations, request status updates, or volunteer assignments.

# Features
## Admins can create system-wide notifications.
## Users receive notifications relevant to their role.
## Notifications include title, message, and recipient user ID.
## Notifications are stored in a database table and can be displayed on the frontend.
## Notification delivery may be extended to email or push in future updates.

# How It Works
## Admin or system event triggers a notification.
## A notification is stored in the database and assigned to a specific user.
## Users can fetch their unread notifications through the API.
## Notifications can be marked as read or deleted.

# Database Model
Key file: models/notification.js

# Fields:
## id (INTEGER, primary key)
## userId (INTEGER, foreign key to User)
## title (STRING)
## message (TEXT)
## isRead (BOOLEAN, default: false)
## createdAt, updatedAt

# API Endpoints
Key file: routes/notificationRoutes.js
All routes under /api/notifications

## Create Notification
### POST /api/notifications
### Admin only
### Example:
`{`
  `"userId": 5,`
  `"title": "Campaign Approved",`
  `"message": "Your campaign 'Winter Aid' has been approved."`
`}`

## Get Notifications
### GET /api/notifications/:userId
### Accessible to user with matching userId

## Mark as Read
### PATCH /api/notifications/:id
### Updates isRead status
`{`
  `"isRead": true`
`}`

# Key Files
## * models/notification.js → Sequelize model for notification entries
## * controllers/notificationController.js → Logic for creating, fetching, and marking notifications
## * routes/notificationRoutes.js → Routing for notifications
## * middleware/authMiddleware.js → JWT-based route protection
## * middleware/roleMiddleware.js → Admin-only for sending notifications