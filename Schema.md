users
| column name	    | data type	    | details	        |   
|       ---   	    |    ---	    |     ---	        |
| id          	    | integer   	| not null, p-key   |   
| email  	        | string  	    | not null, unique 	| 
| password_digest  	| string  	    | not null  	    | 
| session_token  	| string   	    | not null  unique 	| 

restaurants
| column name       | data type     | details           |   
| ---   	        | ---	        | ---	            |
| id           	    | integer       | not null, p-key   |   
| name  	        | string  	    | not null          |   	
| capacity  	    | integer  	    | not null  	    |  

resverations
| column name       | data type     | details           |   
| ---   	        | ---	        | ---	            |
| id                | integer       | not null, p - key |  
| user_id          	| integer       | not null, f-key   |   
| restaurant_id  	| integer  	    | not null, f-key  	|   	
| party_size  	    | integer  	    | not null  	    |  

ratings
| column name       | data type     | details           |   
| ---   	        | ---	        | ---	            |
| id                | integer       | not null, p - key |  
| user_id          	| integer       | not null, f-key   |   
| restaurant_id  	| integer  	    | not null, f-key  	|   	
| rating  	        | integer  	    | not null  	    |  

reviews
| column name       | data type     | details           |   
| ---   	        | ---	        | ---	            |
| id                | integer       | not null, p - key |  
| user_id          	| integer       | not null, f-key   |   
| restaurant_id  	| integer  	    | not null, f-key  	|   	
| body  	        | string 	    | not null  	    |  
| timestamps 	    | time 	        | not null  	    |  

favorite
| column name       | data type     | details           |   
| ---   	        | ---	        | ---	            |
| id                | integer       | not null, p - key |  
| user_id          	| integer       | not null, f-key   |   
| restaurant_id  	| integer  	    | not null, f-key  	|  
users
|   column name	|   data type	|   details	|
|---	        |---	        |---	        |
|   id	|   integer	|  not null, primary key 	|  
|   email	|  string 	|   not null, unique	|   
|   password_digest	| string  	| not null  	|   

|  column name	|  data type	|  details	|
|---	|---	|---	|
|  id	|  integer	|  not null, primary key	|
|  email	|  string	|  not null, unique	|
|  password_digest	|  string	|  not null	|
|  session_token	|  string	|  not null, unique	|
