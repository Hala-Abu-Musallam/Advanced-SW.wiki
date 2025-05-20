# Volunteer System

This module manages basic volunteer-related functionality within the HopeConnect platform. Volunteers are essential actors in supporting orphans and contributing to humanitarian efforts.



##  Features Supported

Currently, the system supports the following operations:

- Registering a new volunteer.
- Automatically sending a welcome email upon registration.
- Retrieving all registered volunteers.



##  How It Works

- A volunteer fills out a registration form.
- The system stores the volunteer's data in the database using Sequelize.
- Upon successful registration, a **welcome email** is sent to the volunteer via **Nodemailer**.
- The data is retrieved using a `GET` request for admin or internal use.



## 📁 Key Files

### `controllers/volunteerController.js`

- **registerVolunteer(req, res)**  
  Creates a new volunteer using data from the request body and sends a welcome email.

- **getAllVolunteers(req, res)**  
  Retrieves all volunteers from the database.

### `routes/volunteerRoutes.js`

Defines the following endpoints:
- `POST /api/volunteers/` ➝ register a new volunteer  
- `GET /api/volunteers/` ➝ get a list of all volunteers

### `models/volunteer.js`

Defines the Sequelize model for a volunteer with the following fields:
- `name` (string, required)
- `email` (string, unique, required)
- `phone` (string, required)
- `skills` (text, required)
- `availability` (string, required)

> There is no foreign key linking this model to the users table in the current implementation.


##  Welcome Email

When a volunteer is registered, an automatic email is sent using Gmail SMTP with the subject:

> “Welcome to HopeConnect 🌟”

This is configured using the `nodemailer` library and environment variables:  
- `MAIL_USER`  
- `MAIL_PASS`



## Authentication & Authorization

- No JWT or token-based authentication is currently required.
- No role-based access control is applied yet.
- All routes are public and unprotected.



##  API Endpoints

| Method | Endpoint             | Description                       |
|--------|----------------------|-----------------------------------|
| POST   | `/api/volunteers/`   | Registers a new volunteer         |
| GET    | `/api/volunteers/`   | Returns all registered volunteers |


##  Example Request (POST)

```json
POST /api/volunteers/
{
  "name": "Lina Ahmad",
  "email": "lina@example.com",
  "phone": "0791122334",
  "skills": "Teaching, Organizing Events",
  "availability": "Weekends"
}
```

### Example Response

```json
{
  "message": "Volunteer registered successfully",
  "volunteer": {
    "id": 3,
    "name": "Lina Ahmad",
    "email": "lina@example.com",
    "phone": "0791122334",
    "skills": "Teaching, Organizing Events",
    "availability": "Weekends"
  }
}
```
