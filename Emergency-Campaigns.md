# The Emergency Campaigns Module enables the platform to respond swiftly to crises — such as war, natural disasters, or urgent medical needs — by launching focused donation drives and resource mobilization for orphans and orphanages.

# This feature is especially vital in regions like Gaza, where rapid humanitarian intervention is critical.

# **Main Features**
Launch and manage emergency campaigns
Link orphans and orphanages to specific campaigns
Accept targeted emergency donations
Automatically tag urgent orphan profiles as emergency
Send real-time notifications (email/push) to donors and volunteers
Track campaign progress and donation status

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


# Get All Emergency Campaigns
GET /api/emergency


# **Business Logic**
## Campaigns are time-sensitive and expire after a set number of days
## Expired campaigns are automatically locked for further donations
## Orphans can be auto-tagged as emergency if linked to a crisis-flagged orphanage
## Admins can manually deactivate or archive completed campaigns


