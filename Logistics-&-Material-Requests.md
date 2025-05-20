
**The Logistics and Material Requests module is responsible for managing the tangible support that orphanages and children may need — including food, clothing, school supplies, hygiene products, medical equipment, or furniture.**

**This system ensures that orphanages can submit itemized requests, donors and volunteers can respond, and admins can coordinate efficient delivery of these physical resources.**

# **Main Features**
## Submit detailed material requests by orphanages
## Specify quantity, type, urgency, and delivery location
## Track request status (pending, accepted, in-delivery, completed)
## Enable volunteers to fulfill or deliver materials
## Admin visibility and confirmation for logistics operations
## Link material requests to emergency campaigns when needed


# **Folder Structure**
## models/request.js
## routes/requestRoutes.js
## controllers/requestController.js
## middlewares/authMiddleware.js


# **Material Request Model**
# Add Logistics Request
# POST /api/logistics
# Requires authentication

# getAllLogistics
# GET /api/logistics
# Available to admins and verified volunteers

Upload photos of requests
POST /api/logistics

Update Delivery Location
PUT/api/logistics/1/location
Body:
`{`
  `"latitude": 31.524,`
  `"longitude": 34.435`
`}`
Accessible by admins or assigned volunteers

Update Delivery Schedule
PUT /api/logistics/1/schedule
`{`
  `"pickup": "2025-05-17T11:00:00Z",`
  `"delivery": "2025-05-17T15:00:00Z"`
`}`

# **Material request insights include:**
## Most requested items
## Request fulfillment rate
## Delivery delays and bottlenecks
## Location-based logistics heatmaps





