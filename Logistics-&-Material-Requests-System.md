# Logistics & Material Requests System
This module handles the creation and distribution of volunteer opportunities on the HopeConnect platform. When a new volunteer request is created, the system automatically matches it with volunteers based on their skills and sends them notifications.

## Features

- Admins can create volunteer requests with titles, descriptions, and required skills.
- Volunteers with matching skills automatically receive notifications.
- All requests are stored in the database.
- All volunteers can view the list of available requests.


## Database Model

### File: `models/request.js`

Sequelize model for storing volunteer requests.

#### Fields:
- `title` (STRING, required): Title of the request.
- `description` (TEXT, required): Detailed description of the opportunity.
- `required_skills` (TEXT, required): A comma-separated list of required skills.

#### Example Record:
```json
{
  "title": "Teach Programming",
  "description": "We need a volunteer to teach basic Python to teens.",
  "required_skills": "Python, teaching"
}
```

---

## Controllers

### File: `controllers/requestController.js`

### 1. Create Request
**Route:** `POST /api/requests`  
**Description:** Creates a new request and notifies matching volunteers.

#### Request Body:
```json
{
  "title": "Teach Programming",
  "description": "We need a volunteer to teach basic Python to teens.",
  "required_skills": "Python, teaching"
}
```

#### Logic:
- Saves the request.
- Extracts skill keywords from `required_skills`.
- Iterates through all volunteers.
- If a volunteer has matching skills, sends a notification.

#### Success Response:
```json
{
  "message": "Request created and notifications sent.",
  "request": {
    "id": 1,
    "title": "Teach Programming",
    "description": "..."
  }
}
```

### 2. Get All Requests
**Route:** `GET /api/requests`  
**Description:** Retrieves all volunteer requests.

#### Response:
```json
[
  {
    "id": 1,
    "title": "Teach Programming",
    "description": "...",
    "required_skills": "Python, teaching"
  }
]
```


## Routes

### File: `routes/requestRoutes.js`

- `POST /api/requests` → Create a new volunteer request
- `GET /api/requests` → Get all requests


## Integration with Notification System

When a new request is created, volunteers with relevant skills receive a message via the Notification system:

```js
await Notification.create({
  volunteer_id: volunteer.id,
  message: `فرصة تطوع جديدة: ${title} - ${description}`
});
```
