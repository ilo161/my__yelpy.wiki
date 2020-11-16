# Backend Routes

## HTML
 * <code> GET / StaticPagesController#root</code>

## API Endpoints
### <code>users</code> 
 * <code> GET /api/users</code> - returns all relevant information per user to the UserShowComponent
 * <code> GET /api/users/:userId </code> - returns all relevant information for a specific user to the ProfilePageComponent
 * <code> POST /api/users</code> - sign up a new user

### <code>session</code>
 * <code> POST /api/session </code> - log in
 * <code> DELETE /api/session </code> - log out

### <code> businesses </code>
 * <code> GET /api/businesses </code> - returns relevant business via search by category or zipcode or amenities
 * <code> GET /api/businesses/:businessId </code> - returns one business show page
 * <code> POST /api/businesses/:businessId </code> - creates business to db
 * <code> PATCH /api/businesses/:businessId </code> - updates business page
 * <code> DELETE /api/businesses/:businessId </code> - deletes business

### <code> reviews </code>
 * <code> GET /api/reviews/:businessId </code> - returns relevant business reviews
 * <code> GET /api/reviews/:reviewId </code> - returns one review
 * <code> POST /api/reviews/:reviewId </code> - creates new review to db
 * <code> PATCH /api/reviews/:reviewId </code> - updates review 
 * <code> DELETE /api/reviews/:reviewId </code> - deletes review

?? <code> /api/businesses/:businessId/reviews </code> ??
