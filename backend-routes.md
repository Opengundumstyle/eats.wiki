###  HTML
  * `GET/` -`StaticPagesController#root`
### API Endpoints

   #### `users`

  * `GET/api/users` - returns the user informations within business page
  * `GET/api/user/:id` -return a singular user information on business page
  * `POST/api/users` - sign up
  
  
   #### `sessions`
  * `POST/api/session`  - log in
  * `DELETE/api/session`  - log out

   #### `businesses`
  * `GET/api/businesses` - find restaurants by categories
  * `GET/api/businesses/:id` - returns restaurant details
  
   #### `reviews`
  * `Get/api/businesses/:id/reviews` - display all reviews from on business detail page
  * `POST /api/businesses/:id/reviews` -create review in business page
  * `PATCH /api/reviews/:id` - edit review for current user
  * `DELETE /api/reviews/:id` - delete review for current user




  
