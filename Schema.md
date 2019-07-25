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

favorite

|  column name	|  data type	|  details	|
|---	|---	|---	|
|  id	|  integer	|  not null, primary key	|
|  user_id	|  integer	|  not null, foreign key	|
|  restaurant_id	|  integer	|  not null, foreign key	|

restaurant_description

|  column name	|  data type	|  details	|
|---	|---	|---	|
|  id	|  integer	|  not null, primary key	|
|  restaurant_id	| integer	|  not null, foreign key	|
|  	|  	|  	|
|  	|  	|  	|
|  	|  	|  	|
