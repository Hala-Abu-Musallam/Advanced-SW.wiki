# The Emergency Campaigns module allows the platform to respond rapidly to urgent situations — such as war, natural disasters, or critical medical needs — by launching targeted donation drives or urgent resource requests for orphans and orphanages.

# This feature is especially crucial in areas like Gaza where immediate humanitarian response is essential.

# **Main Features**
Launch and manage emergency campaigns
Associate orphans and orphanages to specific campaigns
Accept targeted emergency donations
Tag urgent orphan profiles as “emergency”
Send out push/email notifications to donors & volunteers
Track progress and funding status per campaign


# **Folder Structure**
## models/emergencyCampaign.js
## controllers/emergencyController.js
## routes/emergencyRoutes.js
## middlewares/authMiddleware.js

# Create Emergency Campaign
POST /api/emergency
Body:
`{`
  `"title": "Emergency Medical Help",`
  `"description": "Urgent surgery needed for child",`
  `"type": "Medical",`
  `"priority": "High",`
  `"targetAmount": 1000,`
  `"deadline": "2025-06-01"`
`}`
# Update Emergency campaign
PUT /api/emergency/1
Body:
`{`
  `"title": "New title for campaign",`
  `"description": "Updated description"`
`}`

# donateToCampaign
POST/api/emergency/1/donate
Body:
`{`
  `"amount": 50`
`}`

# deactivateCampaign
POST/api/emergency/1/deactivate

# Get All Emergency Campaigns
GET /api/emergency

# ID (Get Single Campaign)
GET /api/emergency/1

# **Business Logic**
## Campaigns are time-sensitive and expire after X days
## Expired campaigns are locked for donation
## Orphans can be auto-tagged if linked to an emergency orphanage
## Admins can manually close or archive completed campaigns


