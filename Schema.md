users

|  column name	|  data type	|  details	|
|---	|---	|---	|
|  id	|  integer	|  not null, primary key	|
|  email	|  string	|  not null, unique	|
|  password_digest	|  string	|  not null	|
|  session_token	|  string	|  not null, unique	|

restaurants 

|  column name	|  data type	|  details	|
|---	|---	|---	|
|  id	|  integer	|  not null, primary key	|
|  name	|  string	|  not null	|
|  capacity	|  integer	|  not null	|
|  days_open	|  integer	|  not null	|
|  hours_open	|  time	|  not null	|

reservations

|  column name	|  data type	|  details	|
|---	|---	|---	|
|  id	|  integer	|  not null, primary key	|
|  user_id	|  integer	|  not null, foreign key	|
|  restaurant_id	|  integer	|  not null, foreign key	|
|  party_size	|  integer	|  not null	|
|  reservation_time	|  time	|  not null	|
|  reservation_date	|  date	|  not null	|

ratings

|  column name	|  data type	|  details	|
|---	|---	|---	|
|  id	|  integer	|  not null, primary key	|
|  user_id	|  integer	|  not null, foreign key	|
|  restaurant_id	|  integer	|  not null, foreign key	|
|  rating	|  integer	|  not null	|

reviews

|  column name	|  data type	|  details	|
|---	|---	|---	|
|  id	|  integer	|  not null, primary key	|
|  user_id	|  integer	|  not null, foreign key	|
|  restaurant_id	|  integer	|  not null, foreign key	|
|  body	|  string	|  not null	|
|  timestamps	|  time	|  not null	|

favorites

|  column name	|  data type	|  details	|
|---	|---	|---	|
|  id	|  integer	|  not null, primary key	|
|  user_id	|  integer	|  not null, foreign key	|
|  restaurant_id	|  integer	|  not null, foreign key	|

restaurant_descriptions

|  column name	|  data type	|  details	|
|---	|---	|---	|
|  id	|  integer	|  not null, primary key	|
|  restaurant_id	| integer	|  not null, foreign key	|
|  address	|  string	|  not null	|
|  neighborhood	|  string	|  not null	|
|  hours_of_operation	| time	|  not null	|
|  cuisines	|  string	|  not null	|
|  dining_style	|  string	|  not null	|
|  dress_code	|  string	|  not null	|
|  payment_options	|  string	|  not null	|
|  executive_chef	|  string	|  not null	|
|  website	|  string	|  not null	|
|  phone_number	|  string	|  not null	|

menus

|  column name	|  data type	|  details	|
|---	|---	|---	|
|  id	|  integer	|  not null, primary key	|
|  restaurant_id	|  integer	|  not null, foreign key	|

menu_items

|  column name	|  data type	|  details	|
|---	|---	|---	|
|  id	|  integer	|  not null, primary key	|
|  menu_id	|  integer	|  not null, foreign key	|
|  dish_name	|  string	|  not null	|
|  dish_description	|  string	|  not null	|
|  dish_price	|  integer	|  	|

photos

|  column name	|  data type	|  details	|
|---	|---	|---	|
|  id	|  integer	|  not null, primary key	|
|  user_id	|  integer	|  not null, foreign key	|
|  description	|  string	|  not null	|
