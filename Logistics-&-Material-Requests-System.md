# Logistics & Material Requests System
The Logistics & Material Requests module allows orphanage managers and admin users to create, manage, and track requests for physical goods or logistical needs such as food, clothing, school supplies, and medical items. It ensures streamlined communication between orphanages and donors or logistics coordinators.

# Features
### Orphanages can create material/logistical requests.
### Each request contains details like item name, quantity, priority level, and status.
### Admins can view all requests and update their statuses (e.g., pending, approved, fulfilled).
### Requests are stored in a relational database using Sequelize.
### Volunteers or donors may be matched with requests in future iterations.

# How It Works
### Users with the orphanage role can submit new material requests.
### Each request is stored in the materials table with the associated orphanage.
### Admins review, approve, or reject requests.
### Requests can have statuses like "pending", "approved", "fulfilled", or "rejected".

# Database Model
Key file: models/material.js
## Fields include:
### id (INTEGER, primary key)
### orphanageId (INTEGER) → foreign key to orphanage
### item_name (STRING)
### quantity (INTEGER)
### priority_level (ENUM: low, medium, high)
### status (ENUM: pending, approved, fulfilled, rejected)
### createdAt, updatedAt

# API Endpoints
Key file: routes/materialRoutes.js
All routes under /api/materials
## Create Request
### POST /api/materials
### Requires orphanage role
### Example:
### `{`
###   `"item_name": "Winter Jackets",`
###   `"quantity": 40,`
###   `"priority_level": "high"`
### `}`

## View All Requests
### GET /api/materials
### Admin only
### Returns a list of all material requests

## Update Request Status
### PUT /api/materials/:id
### Admin only
### Used to change status of a request

`{`
  `"status": "approved"`
`}`

# Key Files
## * models/material.js → Sequelize model for material request entries
## * controllers/materialController.js → Request logic for creating and updating materials
## * routes/materialRoutes.js → API routing for materials
## * middleware/authMiddleware.js → Secures routes with JWT
## * middleware/roleMiddleware.js → Validates roles (orphanage, admin)