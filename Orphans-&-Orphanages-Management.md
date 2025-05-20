# This module is at the heart of HopeConnect. It empowers orphanages to manage orphan profiles while enabling donors and volunteers to engage with orphans in need. All actions are permission-controlled to ensure security and authenticity.

# **Main Features**
## Orphanage registration and authentication
## Full CRUD operations for orphan profiles
## Media upload (orphan's image)
## Display of orphan needs and background information
## Orphan status updates (e.g., sponsored, in-need, emergency)
## Public access to limited orphan listings

# **Folder Structure**
## Located in:
## models/orphan.js -Sequelize model for Orphans
## controllers/orphanController.js -Handles logic for orphan-related requests
## routes/orphanRoutes.js-Defines API routes for orphan actions
## middlewares/authMiddleware.jsManages authentication and permission checks


# **API Endpoints**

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

## Get All Orphans
## GET /api/orphans
## Returns a filtered version (no sensitive data).

## Get Orphan by ID
## GET /api/orphans/:id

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
## Image uploads are handled using Multer
## Image URLs are saved in the orphan’s database record

# **Business Logic**
## Orphan status can be:
## in-need
## sponsored
## emergency
## Needs must be structured and stored as an array
