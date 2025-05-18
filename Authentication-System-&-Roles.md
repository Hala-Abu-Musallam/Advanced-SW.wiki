# **Authentication & Roles**
## This module is responsible for handling:
### -User registration and login
### -JWT-based authentication
### -Role-based authorization (admin, donor, volunteer)
### -Securing protected routes using middleware
## All users must log in to access the system. After login, a JWT token is returned and used to authorize requests.

# **Supported User Roles**
## -Admin: Has full access to manage users, orphans, donations, and other modules.
## -Donor: Can make donations and view their donation history.
## -Volunteer: Can register as a volunteer and update their profile.

# **How It Works**
## -When a user registers, they provide a username, email, password, and role.
## -Passwords are securely hashed using bcrypt before being stored in the database.
## -Upon successful login, the user receives a signed JWT token.
## -This token is required in the Authorization header for all protected API routes.
## -Middleware functions validate the token and check the user’s role before allowing access.

# **Key Files**
## -authcontroller.js → Contains the logic for login and registration.
## -authmiddleware.js → Checks for a valid JWT token.
## -rolemiddleware.js → Verifies if the user has the correct role for a specific route.
## -user.js → Sequelize model for storing user data.
## -userRole.js → Sequelize model for managing user roles.


# **Register Route**
## POST /api/auth/register
## Example request:

### `{`
### `"username": "donor1",`
### `"email": "donor1@example.com",`
### `"password": "123456",`
### `"role_name": "donor"`
### `}`


## Expected response:
### `{`
### `"message": "User registered successfully",`
### `"user": {`
### `"username": "donor1",`
### `"role": "donor"`
### `}`
### `}`


 # **Login Route**
## POST /api/auth/login
## Example request:

### `{`
### `"username": "admin123",`
### `"password": "123456"`
### `}`

## Expected response:
`### {`
`### "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",`
`### "user": {`
`### "username": "admin123",`
`### "role": "admin"`
`### }`
`### }`

## The token must be sent in the request headers like this:
## Authorization: Bearer 'token'



# **Middleware Summary**
## -The auth middleware checks if the token is valid and not expired.
## -The role middleware checks if the user has permission to access the requested route.

## Example logic:
### If a donor tries to access an admin-only route, they will receive an "Access Denied" message.








