## Tech Stack

- NodeJS + ExpressJS
- Postgresql
- Javascript + Jquery
- Bootstrap

## Routes

```
GET    /                   # Home page- displays the list of maps
GET    /login              # Login Page
POST   /login              # User logs in and cookie session is saved
GET    /register           # Register Page
POST   /register           # New user is added to database and is logged in with cookie saved
GET    /map/:id            # Map Page- displays single map
POST   /map/:id            # Single map page allows user to  edit the map page
UPDATE /map/:id/pointer/:id        # Creates a pointer and saves it to map and database
GET    /createMap          # Create a New Map Form Page
POST   /createMap          # User submits a new form and saves it to database then gets redirected to /map/:id
GET    /profile            # Displays user information and favourited/contributed maps
POST   /profile            # Button which redirects user to profile page
POST   /favourite          # Changes the favourite value row in database to true 
```