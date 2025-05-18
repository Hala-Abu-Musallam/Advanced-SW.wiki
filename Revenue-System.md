# **Revenue System**
## This module is responsible for calculating how much revenue the platform has generated from donations. The revenue is derived from a fixed percentage (2%) taken from each monetary donation as a platform fee.

## The purpose of this feature is to give administrators insight into the system's sustainability and financial performance.



# ** What It Does**
## -It sums up the total amount of all donations stored in the database.
## -It also sums up all the platform fees collected from those donations.
## -An optional breakdown route allows admins to see each donation’s platform_fee and related info.

## This module does not charge or deduct fees itself — it only reports the already stored values from the platform_fee field in the donations table.




# # **Endpoint 1: Total Revenue Summary**
## GET /api/revenue

## This endpoint returns:
## -The sum of all donations
## -The sum of all platform fees
## -The applied platform fee rate (currently 2%)

## Example response:

### `{`
### `"success": true,`
### `"message": "Platform revenue calculated successfully.",`
### `"total_donations_amount": "12500.00",`
### `"total_platform_revenue": "250.00",`
### `"fee_rate": "2%"`
### `}`

## This helps admins understand the platform’s current income from donation activity.



**# Endpoint 2: Revenue Breakdown **
## GET /api/revenue/breakdown

## This endpoint returns a detailed list of all donations along with their:
### -amount
### -platform_fee
### -category (monetary or goods)
### -creation date

**## Example response:**

### `{`
### `"success": true,`
### `"data": [`
### `{`
### `"id": 1,`
### `"amount": 100,`
### `"platform_fee": 2,`
### `"category": "monetary",`
### `"created_at": "2025-05-17T14:22:11.000Z"`
### `},`
### `{`
### `"id": 2,`
### `"amount": 150,`
### `"platform_fee": 3,`
### `"category": "goods",`
### `"created_at": "2025-05-17T15:00:00.000Z"`
### `}`
### `]`
### `}`

### This route is useful for building dashboards or visualizing donations over time.



**# Access**
## These endpoints should be restricted to Admin users only, as they expose financial metrics related to the platform’s performance.







