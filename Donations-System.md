# **Donations System**

## This module is responsible for handling all types of donations made by users. It supports both monetary donations and goods (like food, clothes, or supplies). The system allows tracking each donation's details, status, and its link to campaigns when applicable.


# **What It Supports**
## -Monetary donations: Donors can enter amount, currency, and notes.
## -Goods donations: Donors can describe items and estimated value.
## -Admins can approve, reject, or mark donations as delivered.
## -Donations can be linked to emergency campaigns.
## -Donors can view their personal donation history.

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
## POST /api/donations

## Monetary donation example:

### `{`
### `"type": "monetary",`
### `"amount": 100,`
### `"currency": "USD",`
### `"notes": "For Ramadan campaign",`
### `"campaign_id": 2`
### `}`

## Goods donation example:

### `{`
### `"type": "goods",`
### `"description": "10 jackets and 5 blankets",`
### `"estimated_value": 300,`
### `"notes": "Winter items"`
### `}`

## The donation will be saved as pending by default and requires admin approval.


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








