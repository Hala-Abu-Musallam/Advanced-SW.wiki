# Trust System
### The Trust & Transparency module ensures openness and credibility within the HopeConnect platform by allowing administrators to publish public ### reports, statistics, and transparency updates. This helps users and donors remain informed about the organization's efforts and outcomes.
###  Administrators can post, edit, and delete transparency content such as reports, financial summaries, and campaign progress. All transparency data is ### stored in a database and is retrievable via public APIs to be displayed on the frontend.

# Features
## Admins can create new transparency entries.
## Each entry contains a title, description, and content.
## Transparency data is stored in a MySQL database using Sequelize.
## Anyone (even unauthenticated users) can access and view transparency content.
## Admin-only access for creating, editing, and deleting entries.

# Role Authorization
## Only users with the Admin role are authorized to:
### Create new reports
### Edit existing entries
### Delete reports
### Role checks are enforced inside controller logic using the userRole table.

# Database Model
## Key file: models/trust.js
## The Sequelize model trust.js includes the following fields:
### id (INTEGER, primary key)
### title (STRING) → Title of the report or update
### description (STRING) → Short description or summary
### content (TEXT) → Full report or detailed message
### createdAt / updatedAt → Timestamps

# API Endpoints
## Key file: routes/trustRoutes.js
## All routes are under the /api/trust path.
## Create Transparency Entry
### POST /api/trust
### Requires: Admin role
### Example Request:
`{`
  `"title": "2024 Donation Report",`
  `"description": "Summary of donations for 2024",`
  `"content": "In 2024, we received 0,000 from 120 donors..."`
`}`
### Expected Response:
### `{`
###   `"message": "Trust entry created successfully",`
###   `"trust": {`
###     `"id": 1,`
###     `"title": "2024 Donation Report"`
###   `}`
### `}`

## Get All Entries
### GET /api/trust
### Publicly accessible
### Returns a list of all published transparency entries
### Example Response:
### `[`
###   `{`
###     `"id": 1,`
###     `"title": "2024 Donation Report",`
###     `"description": "Summary of donations for 2024",`
###     `"content": "In 2024, we received 0,000..."`
###   `}`
### `]`

## Update Entry
### PUT /api/trust/:id
### Requires: Admin role
### Used to update the title, description, or content of an entry
### Example:
### `{`
###   `"title": "Updated Report Title"`
### `}`

## Delete Entry
### DELETE /api/trust/:id
### Requires: Admin role
### Permanently deletes the specified trust entry

# Key Files
## * models/trust.js → Sequelize model for transparency entries
## * controllers/trustController.js → Logic for creating, retrieving, updating, and deleting entries
## * routes/trustRoutes.js → API routes for Trust system
## * middleware/authMiddleware.js → Validates JWT token
## * middleware/roleMiddleware.js → Ensures only Admins can create/edit/delete

