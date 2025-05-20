# ** Admin Panel**
## The Admin Panel allows platform administrators to manage users, monitor donation activity, and track revenue. It is fully protected by authentication and role-based access (admin only).


# ** Access Control**

## All admin routes are protected by:
### -authenticateToken: Verifies valid JWT token
### -verifyAdmin: Ensures the user has admin role


# **Features**
## 1. Admin Signup
### -URL: POST /api/auth/signup

### -Body:
#### `{`
####   `"username": "reem_admin",`
####   `"email": "reem@email.com",`
####   `"password": "reem123",`
####   `"role_name": "admin",`
####   `"description": "System admin"`
#### `}`


## 2. Admin Login
### -URL: POST /api/auth/login
### -Returns: JWT token with role admin


## 3. View All Users
### -URL: GET /api/admin/users
### -Description: Returns all users with their roles and registration info.



## 4. Delete User
### -URL: DELETE /api/admin/users/:id
### -Description: Permanently deletes user by ID.



## 5. Platform Revenue
### -URL: GET /api/info/revenue/total
### -Description: Returns total donations amount, total platform revenue, and fee percentage.



## 6. Revenue Breakdown
### -URL: GET /api/info/revenue/breakdown
### -Description: Returns a list of all donations with their fees and categories.



## 7. Transparency Dashboard
### -URL: GET /api/admin/transparency
### -Description: Shows all donations with user info and platform fees for transparency reporting.


# ** Notes**
## -Revenue Calculation: Done automatically on each donation (2% fee using beforeCreate hook)
## -Admin features are not accessible to donors or unauthenticated users.
## -Ensure the platform_fee column and created_at exist in donations table.


