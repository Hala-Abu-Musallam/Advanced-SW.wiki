
**The Logistics and Material Requests module is responsible for managing the tangible support that orphanages and children may need — including food, clothing, school supplies, hygiene products, medical equipment, or furniture.**

**This system ensures that orphans can submit itemized requests, donors and volunteers can respond, and admins can coordinate efficient delivery of these physical resources.**


# **Key Features**
## Submit detailed material requests by orphanages
## Specify quantity, type, urgency, and location
## Track request status (pending, accepted, in delivery, completed)
## Allow volunteers to fulfill or deliver materials
## Admin visibility and confirmation of logistics operations
## Link to emergency campaigns if needed


# **Folder Structure**
## models/request.js
## routes/requestRoutes.js
## controllers/requestController.js
## middlewares/authMiddleware.js


# **Material Request Model**
Add Logistics
POST /api/logistics

getAllLogistics
GET /api/logistics

Upload photos of requests
POST /api/logistics

Update Delivery Location
PUT/api/logistics/1/location
Body:
`{`
  `"latitude": 31.524,`
  `"longitude": 34.435`
`}`


Update Delivery Schedule
PUT /api/logistics/1/schedule
`{`
  `"pickup": "2025-05-17T11:00:00Z",`
  `"delivery": "2025-05-17T15:00:00Z"`
`}`

# **Material request insights include:**
## Most requested items
## Fulfillment rates
## Delivery delays
## Location-based logistics heatmaps (future)





