# Notification System
The Notification System in HopeConnect allows volunteers to receive important updates such as application statuses, event assignments, and reminders. Notifications can be created by the system or admins and are displayed in the user's dashboard.

# Features
## ✓ Volunteers can retrieve their personal notifications.
## ✓ Each notification contains a message and a read/unread status.
## ✓ Notifications are linked to specific volunteers via their ID.
## ✓ Admins or system logic can create notifications.
## ✓ Volunteers can mark individual notifications as read.

# Database Model
## Key file: models/notification.js
## Sequelize model includes:
- **message** (TEXT): The content of the notification.
- **is_read** (BOOLEAN): Default is false. Indicates whether the user has read the notification.
- **volunteer_id** (INTEGER): Foreign key linking to the volunteer who receives the notification.
- **timestamps**: Disabled (`timestamps: false`).
- **tableName**: Explicitly set to `'notifications'`.

The model includes a `belongsTo` association with the Volunteer model using `volunteer_id`.

# API Endpoints
## Key file: routes/notificationRoutes.js
## All routes are under the path `/api/notifications`.

### Create Notification
- **POST /api/notifications**
- **Request Body**:
```json
{
  "message": "You have been assigned to Event #5.",
  "volunteer_id": 3
}
```
- **Response**:
```json
{
  "id": 1,
  "message": "You have been assigned to Event #5.",
  "is_read": false,
  "volunteer_id": 3
}
```



###  Get Volunteer Notifications
- **GET /api/notifications/:volunteerId**
- **Returns**: All notifications for the specified volunteer.
- **Response**:
```json
[
  {
    "id": 1,
    "message": "You have been assigned to Event #5.",
    "is_read": false,
    "volunteer_id": 3
  }
]
```



###  Mark Notification as Read
- **PUT /api/notifications/:id/read**
- Marks a single notification as read.
- **Response**:
```json
{
  "message": "Notification marked as read"
}
```

# Key Files
- **models/notification.js**: Sequelize model for notifications.
- **controllers/notificationController.js**: Contains logic for creating, retrieving, and updating notifications.
- **routes/notificationRoutes.js**: Express routes for notification API.

