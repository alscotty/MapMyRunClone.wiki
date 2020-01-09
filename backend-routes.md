# Backend Routes

### HTML
* `Get / StaticPagesController#root`
### API Endpoints
## users
- `GET /api/users` -returns the user information
- `POST /api/users` -sign up
## session
- `POST /api/session` -log in
- `DELETE /api/session` -log out
## routes
- `GET /api/routes` -to display all routes
- `POST /api/routes` -create a new routes
- `GET /api/routes/:id` -show one route
- `PATCH  /api/routes/:id` -edit a route
- `DELETE /api/routes/:id` -delete a route
## coordinates
- `POST /api/routes/:id` -create new coordinate
- `DELETE /api/coordinates` -delete a coordinate
## comments
- `GET /api/routes/:route_id/comments` -to display all comments for a given route
- `POST /api/routes/:route_id/comments` -create a new comment
- `DELETE /api/comments/:id` -remove a comment
## friends
- `POST /api/friends` -friend
- `DELETE /api/friends` -unfriend
- `GET /api/friends` -view current friends

