HTML
* GET / StaticPagesController#root

API Endpoints

users
* GET /api/users - returns user information
* POST /api/users - sign up

session
* POST /api/session - sign in
* DELETE /api/session - sign out

restaurants
* GET /api/restaurants - restaurant index
* GET /api/restaurants/:id - returns restaurant information
* POST /api/restaurants - creates a restaurant
* PATCH /api/restaurants/:id - edits restaurant information
* DELETE /api/restaurants/:id - deletes a restaurant

reservations
* GET /api/reservations/:id - returns reservations information
* POST /api/reservations - creates a reservation
* PATCH /api/reservations/:id - edits reservations information
* DELETE /api/reservations/:id - deletes a reservation

ratings
* POST /api/restaurants/:id/rating - creates a rating for a restaurant
* DELETE /api/restaurants/:id/rating - deletes rating for restaurant

reviews
* POST /api/restaurants/:id/reviews - creates a review for a restaurant
* PATCH /api/restaurants/:id/reviews/:review_id - edits a review for a restaurant
* DELETE /api/restaurants/:id/reviews/:review_id - deletes review for restaurant

favorites
* POST /api/restaurants/:id/favorite - set restaurant as a favorite
* DELETE /api/restaurants/:id/favorite - unfavorites a restaurant

restaurant_descriptions
* GET /api/restaurant_descriptions/:id - returns restaurant_descriptions
* POST /api/restaurant_descriptions - creates a restaurant_descriptions
* PATCH /api/restaurant_descriptions/:id - edits restaurant_descriptions
* DELETE /api/restaurant_descriptions/:id - deletes restaurant_descriptions

menu
* GET /api/menu/:id - returns menu information
* POST /api/menu/ - creates a menu
* PATCH /api/menu/:id - edits menu information
* DELETE /api/menu/:id - deletes a menu

menu_items
* GET /api/menu_items/:id - returns menu_items information
* POST /api/menu_items - creates a menu_items
* PATCH /api/menu_items/:id - edits menu information
* DELETE /api/menu_items/:id - deletes a menu

photos
* GET /api/photos - photos index
* GET /api/photos/:id - returns a photos information
* POST /api/photos - creates a photos
* PATCH /api/photos/:id - edits a photos information
* DELETE /api/photos/:id - deletes a photo