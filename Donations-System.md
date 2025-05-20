# **Donations System**
## This module handles all donations submitted by users, including their type, amount, category, and status.
## It supports monetary donations and categorizes them based on purpose. Each donation is associated with a registered donor.


# **What It Supports**
## -Creating a donation (type, amount, category)
## -Viewing donations per user (donor role)
## -Admin viewing of all donations
## -Automatic platform revenue calculation (2%)
## -Status field (default is pending)


#** Key Files**
## -donationcontroller.js: Logic for creating and retrieving donations
## -donations.js: Sequelize model defining the schema and 2% fee hook
## -donationroutes.js: Routes for donor/admin access to donations
## -revenuecontroller.js: For calculating platform revenue (admin only)




# **How It Works**
## -Only authenticated users with the donor role can create donations.
## -Admins can view all donations in the system, including user info.
## -Each donation includes:
## -Type (money)
## -Amount
## -Category (medical, education, etc.)
## -Platform fee (calculated automatically)
## -Status (defaults to pending)



# **Creating a Donation**
## -Route: POST /api/donations
## -Role: donor
## -Example request body:

### `{`
###   `"type": "money",`
###   `"amount": 100,`
###   `"category": "medical"`
### `}`

## -user_id is automatically extracted from the JWT token.
## -platform_fee is calculated automatically as 2% using a Sequelize hook.





# **Viewing Donations (Donor)**
## -Route: GET /api/donations/my
## -Role: donor
## -Returns all donations submitted by the logged-in donor.



# **Viewing Donations (Admin)**
## -Route: GET /api/donations/admin
## -Role: admin
## -Returns all donations in the system joined with user information.



# **Platform Fee (Revenue)**
## -Calculated in donations.js using a beforeCreate Sequelize hook.
## -The system stores the fee in the platform_fee column.
## -The fee is 2% of the donation amount.






