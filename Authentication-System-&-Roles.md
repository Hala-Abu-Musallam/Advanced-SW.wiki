# **Authentication & Roles**

## This module is responsible for handling:
### - User registration and login  
### - JWT-based authentication  
### - Role-based authorization (admin, donor)  
### - Securing protected routes using middleware  

## All users must log in to access the system. After login, a JWT token is returned and used to authorize requests.


# **Supported User Roles**

## - Admin: Has access to manage users, donations, and view revenue.  
## - Donor: Can make donations and view their own donations.  


# **How It Works**

## - When a user registers, they provide a username, email, password, and role.  
## - Passwords are hashed using bcrypt before storing them.  
## - Upon login, a signed JWT token is returned.  
## - The token must be sent in the `Authorization` header with protected requests.  
## - Middleware functions validate the token and role before allowing access.


# **Key Files**

## - `authcontroller.js` → Logic for login and signup  
## - `authmiddleware.js` → Verifies JWT token  
## - `rolemiddleware.js` → Checks if the user has allowed role  
## - `user.js` → Sequelize model for storing user info  
## - `userrole.js` → Sequelize model for storing user roles


# **Register Route**

## `POST /api/auth/signup`

### Example request:

# ### `{`
# ###   `"username": "donor1",`
# ###   `"email": "donor1@example.com",`
# ###   `"password": "123456",`
# ###   `"role_name": "donor",`
# ###   `"description": "Food campaign donor"`
# ### `}`

## The token must be included in the request headers as:
### Authorization: Bearer <token>



# **Middleware Summary**
## - authmiddleware.js: Validates JWT token
## - rolemiddleware.js: Restricts access based on allowed roles
## Example:
###  If a donor tries to access an admin-only route, the system responds with:

# ### `{`
# ###   `"message": "Access denied: insufficient role"`
# ### `}`








