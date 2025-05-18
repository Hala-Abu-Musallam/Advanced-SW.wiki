# **Donations System**

## This module is responsible for handling all types of donations made by users. It supports both monetary donations and goods (like food, clothes, or supplies). The system allows tracking each donation's details, status, and its link to campaigns when applicable.


# **What It Supports**
## -Create a donation (type, amount, category)
## -Track donation status (pending, approved, rejected, etc.)
## -View donations for each user (donor) or all (admin)
## -Statuses are updated by admin manually
## -Platform may later calculate revenue using platform fees (see Revenue System)



# **Key Files**
## -donationcontroller.js → Contains the logic to create, view, update, and delete donations.
## -donations.js → Sequelize model that defines the donation schema.
## -donationroutes.js → Routes used to access donation APIs.
## -revenuecontroller.js (optional) → Calculates platform revenue from donations.


# **How It Works**
## -Any logged-in user with role donor can create a new donation.
## -Admins can view all donations, filter by type or status, and update them.
## -Each donation includes information such as type (money/goods), status, and donor ID.
## -Donations can be connected to emergency campaigns during creation.
## -Admins can monitor how much was donated per campaign or user.



# **Creating a Donation**
## Only authenticated users with the "donor" role can create donations.
## POST /api/donations

## Expected request body:
### `{`
### `"type": "monetary",`
### `"amount": 100,`
### `"category": "general"`
### `}`

## -type: The donation type (e.g., monetary or goods)
## -amount: The numeric value of the donation (required)
## -category: A string to classify the donation (e.g., “general”, “urgent”)

## Note: user_id is automatically retrieved from the token. You don’t need to send it.



# **Viewing Donations**
## Donors can view their personal donations using:
### GET /api/donations/my

## Admins can see all donations using:
### GET /api/donations

## You can also get a single donation by ID:
### GET /api/donations/:id



# **Updating a Donation**
## Admins can update donation status (e.g. approve, reject, delivered):
### PUT /api/donations/:id

## This route can also be used to add notes or link the donation to a campaign later.



# **Deleting a Donation**
## Only admins can delete a donation from the system:
### DELETE /api/donations/:id

## Use this if a donation was invalid or submitted in error.



**# Donation Status Flow**
## Every donation has a status field which can be one of:

### -pending → the default state
### -approved → validated by admin
### -rejected → not accepted
### -delivered → for goods
### -transferred → for monetary donations that reached destination


# **Access Control**
-Donors can create and view their donations.
-Admins can view all donations and change statuses.








