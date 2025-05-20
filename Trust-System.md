## Trust & Transparency Module

This module ensures openness and credibility within the **HopeConnect** platform by verifying NGOs through external APIs and allowing users to submit reviews for verified NGOs. All data is stored securely in a MySQL database using Sequelize ORM.



###  Features

-  Verify NGOs using external trusted data sources.
-  Submit reviews with ratings and comments for verified NGOs.
-  View all registered NGOs along with user-submitted reviews.
-  Update existing reviews.



###  How It Works

- An NGO can be verified by searching its name through an external API (`jsonplaceholder.typicode.com/users`).
- If a match is found, the NGO is added (or updated) in the database and marked as `verified`.
- Each NGO record includes:
  - `ngoName`
  - `verified` (boolean)
  - `source` (API source)
  - `mission` (short purpose statement)
  - `url` (organization link)
- Authenticated users can write reviews on NGOs including:
  - `userName`
  - `rating`
  - `comment`


###  Database Models

####  models/trust.js

| Field      | Type      | Description                              |
|------------|-----------|------------------------------------------|
| ngoName    | STRING    | The name of the NGO                      |
| verified   | BOOLEAN   | Indicates if the NGO is verified         |
| source     | STRING    | Source of verification                   |
| mission    | TEXT      | Brief description of NGO mission         |
| url        | STRING    | NGO website or profile link              |

####  models/review.js

| Field      | Type      | Description                              |
|------------|-----------|------------------------------------------|
| trustId    | INTEGER   | Foreign key linked to NGO (Trust)        |
| userName   | STRING    | Name of the reviewer                     |
| rating     | INTEGER   | Rating value                             |
| comment    | TEXT      | Review content                           |



### API Endpoints

All endpoints are available under `/api/trust`.

####  Verify NGO  
**GET** `/api/trust/verify-ngo?ngoName=example`  
Searches and verifies the NGO name using external API.

####  Get All NGOs  
**GET** `/api/trust/all-ngos`  
Returns a list of all NGOs along with their associated reviews.

#### Add Review  
**POST** `/api/trust/review`  
Add a new review to a verified NGO.  
**Request Body:**
```json
{
  "trustId": 1,
  "userName": "Sarah",
  "rating": 4,
  "comment": "Very trustworthy organization"
}
 Get Reviews for NGO
GET /api/trust/reviews/:trustId
Returns all reviews for a specific NGO.

 Update Review
PUT /api/trust/review/:id
Update a specific review.
Request Body:

`{`
  `"userName": "Sarah A.",`
  `"rating": 5,`
  `"comment": "Updated feedback after second interaction"`
`}`
##  Key Files
## File    	                     Description
## models/trust.js	                Sequelize model for NGO verification
## models/review.js                Sequelize model for reviews
## controllers/trustController.js	Controller logic for all endpoints
## routes/trustRoutes.js   	Express routes for the trust system

