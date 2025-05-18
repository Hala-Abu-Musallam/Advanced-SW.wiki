# This module is at the heart of HopeConnect. It provides orphanages with the ability to manage orphan profiles and allows donors and volunteers to engage with orphans in need. All actions are permission-controlled to ensure security and authenticity.

# **Main Features**
## Orphanage registration and authentication
## CRUD operations for orphan profiles
## Media upload (image of orphan)
## Display orphan needs and background
## Orphan status updates (e.g., sponsored, in-need, emergency)
## Public access to orphan listings (limited info)

# **Folder Structure**
## Located in:
## models/orphan.js — Sequelize model for Orphans
## controllers/orphanController.js
## routes/orphanRoutes.js
## middlewares/authMiddleware.js


# **Orphanage Registration**

## Add Orphan
## Authenticated orphanages can add orphans:
## POST /api/orphans
## Body:
`## {`
`##   "fullName": "IsraaSalman",`
`##   "age": 9,`
`##   "gender": "Female",`
`##   "educationStatus": "In university",`
`##   "healthCondition": "Good",`
`##   "image": "https://example.com/image.jpg"`
`## }`

## View Orphans
## Public users or donors can view a list of all orphans via:
## GET /api/orphans
## Returns a filtered version (no sensitive data).

## Update Orphan Details
## PUT /api/orphans/:id
## Body:
`## {`
`##   "fullName": "IsraaSalman",`
`##   "age": 10,`
`##   "gender": "Female",`
`##   "educationStatus": "Out of School",`
`##   "healthCondition": "Weak",`
`##   "image": "https://example.com/updated-image.jpg"`
`## }`
## This also updates sponsorship status in the system.

## Delete Orphan Profile
## DELETE /api/orphans/:id
## Only allowed for authenticated orphanages (checked in middleware)


# **Media Handling**
## Image upload is managed via Multer middleware
## Image URL saved in orphan document

# **Business Logic**
## Orphan status can be:
## in-need
## sponsored
## emergency
## Needs must be structured and stored as an array
