# **Revenue System**
## The Revenue System is responsible for calculating and reporting platform revenue generated from donations.
## It is accessible only by users with the admin role.


# **What It Does**
-Automatically calculates 2% platform fee from each donation using a Sequelize hook.
-Provides endpoints to:
-View the total donation amount and total revenue
-View a breakdown of all donations including platform fees


# **Key Files**
## -donations.js: Donation model that includes a platform_fee field and a beforeCreate hook to calculate 2%
## -revenuecontroller.js: Contains logic for aggregating total revenue and listing donation breakdowns
## -revenueroutes.js: Defines admin-only routes to access revenue data



# **How Revenue Is Calculated**
## -Every time a donation is created using Donation.create(...), a beforeCreate hook calculates:
## -platform_fee = amount * 0.02
## -The calculated fee is stored in the platform_fee column in the donations table



# **Revenue Endpoints (Admin Only)**
## 1. Get Total Revenue
### Route: GET /api/info/revenue/total
### Role: admin

### Returns the total amount donated, total platform revenue collected, and the fee rate (2%).

### Example response:
#### `{`
####   `"success": true,`
####   `"message": "Platform revenue calculated successfully.",`
####   `"total_donations_amount": "1000.00",`
####   `"total_platform_revenue": "20.00",`
####   `"fee_rate": "2%"`
#### `}`



## **2. Get Revenue Breakdown**
### Route: GET /api/info/revenue/breakdown
### Role: admin

### Returns a list of all donations with details about platform fees.

### Example response:

#### `{`
####   `"success": true,`
####   `"data": [`
####     `{`
####       `"id": 1,`
####       `"amount": 200,`
####       `"platform_fee": 4,`
####       `"category": "medical",`
####       `"created_at": "2025-05-20T12:00:00.000Z"`
####     `}`
####   `]`
#### `}`








