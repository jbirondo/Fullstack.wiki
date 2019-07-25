Our components are organized as follows:

- Root
  - App
    - NavBar 
    - (main component goes here) 
    - Footer

The following routes, defined in App, will render components between NavBar and Footer.

- /
  * Splash
  * ReservationComponent
  * NearbyReestaurantFilterComponent
  * RecentlyViewedComponent
  * SortByCuisinesFilterComponent
  * eaturedAreasComponent
* /login
  * SessionForm(modal)
* /signup
  * SessionForm(modal)
* /users/:userId
  * UsersInfoComponent
  * UsersReservationsComponent
  * UsersUpcomingReservations
  * UsersPastReservations
  * UsersReviewsComponent
  * UsersFavoritesComponent
* /search
  * RestaurantIndexComponent
    * RestaurantIndexDetailComponent
  * CuisineFilterComponent
  * TimeFilterComponent
  * SeatingOptionsFilterComponent
  * PriceFilterComponent
* /restaurants/:restaurantId
  * RestaurantReservationsComponent
  * RestaurantDetailComponent
  * MenuComponent
    * MenuItemComponent
  * RatingsComponents
  * ReviewIndexComponent
    * ReviewIndexItemComponent