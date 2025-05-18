# **Volunteer System**
## This module manages all volunteer-related functionality within the HopeConnect platform. Volunteers are essential actors in supporting orphans and executing humanitarian efforts. This module allows users with the "volunteer" role to register, manage their profiles, and be matched with relevant service activities.

# **  Features Supported:**
## Users with the volunteer role can:
## Register as volunteers.
## Create and update their volunteer profile.
## View their assigned services or campaigns.
## Get matched with active volunteer opportunities.

# How It Works:
* A user registers with the role name "volunteer".
* Upon successful login, a JWT token is returned and used to authorize requests.
* Volunteer-specific data (like name, city, phone number, availability) is stored in the volunteer model.
* Role authorization is handled inside controller logic using the userRole table.
* Volunteer profile attributes include: Full name,Email,Phone,Skills,Availability,Id (foreign key linking to the user).

# Key Files:
## controllers/volunteerController.js:
### Contains the logic to create, update, delete, and retrieve volunteer data from the database. Also handles authorization checks based on user roles.
## routes/volunteerRoutes.js:
### Defines all REST API endpoints related to volunteer actions, such as registering, updating profiles, and fetching volunteer information.
## models/volunteer.js:
### Sequelize model that defines the structure of the volunteer data in the database, including fields like full_name, skills, availability, phone, and ### userId.
## models/userRole.js:
### Used inside the controller to verify that a user has the "volunteer" role before allowing access to volunteer-related operations.

# ** API Endpoints:**
## Create Volunteer Profile
### Method: POST
### Endpoint: /api/volunteers/create
### Role: Volunteer
### Example request:
`{`
  `"userId": 10,`
  `"full_name": "Lina Ahmad",`
  `"email": "lina@example.com",`
  `"phone": "0791122334",`
  `"skills": "Teaching, Organizing Events",`
  `"availability": true`
`}`

### Expected response:
`{`
  `"message": "Volunteer profile created successfully",`
  `"volunteer": {`
    `"id": 3,`
    `"userId": 10,`
    `"full_name": "Lina Ahmad",`
    `"city": "Nablus"`
  `}`
`}`

## Update Volunteer Profile
### Method: PUT
### Endpoint: /api/volunteers/:id
### Requires Authentication
### Example request:
`{`
  `"phone": "0788776655",`
  `"availability": false,`
  `"skills": "Logistics, Translation"`
`}`

## Get Volunteer by User ID
### Method: GET
### Endpoint: /api/volunteers/by-user/:userId
### Returns a specific volunteer profile linked to the user ID.

## Get All Volunteers
### Method: GET
### Endpoint: /api/volunteers/
### This endpoint is restricted to Admin users and returns all volunteer profiles.

## Delete Volunteer
### Method: DELETE
### Endpoint: /api/volunteers/:id
### Only Admins can delete volunteer profiles.

## Access Control
### All volunteer-related routes require a valid JWT token passed in the Authorization header.
### Role verification is handled via controller logic using userRole.

## Example unauthorized access response:
`{`
  `"error": "Access Denied: You are not authorized as a volunteer"`
`}`

