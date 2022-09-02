## Tables 

- Table for users


| `Users`            | DataType | Validations            |
|---------------	|--------	|-----------------------	|
| `id`          	| Bigint 	| not null, primary key 	|
| `username`        	| String 	| not null, uniqueness true, indexed 	|
| `password_digest` 	| String 	| not null                           	|
| `email`           	| String 	| not null, uniqueness true          	|
| `session_token`   	| String 	| not null, uniqueness true, indexed 	|
| `created_at`      	| Date   	| not null                           	|
| `Updated_at`      	| Date   	| not null                           	|

- Table for Games


| `Games`            | DataType | Validations            |
|---------------	|--------	|-----------------------	|
| `id`          	| Bigint 	| not null, primary key 	|
| `game name`   	| String 	| not null, uniqueness true, indexed 	|
| `uploader_id` 	| Bigint 	| not null                           	|
| `created_at`  	| Date   	| not null                           	|
| `Updated_at`  	| Date   	| not null                           	|

- Table for Reviews

| `Reviews`            | DataType | Validations            |
|---------------	|--------	|-----------------------	|
| `id`          	| Bigint 	| not null, primary key 	|
| `body`        	| String 	| not null              	|
| `reviewer_id` 	| Bigint 	| not null, indexed     	|
| `created_at`  	| Date   	| not null              	|
| `Updated_at`  	| Date   	| not null              	|


- Table for Cart Items

| `CartItems`  	| DataType 	| Validations           	|
|--------------	|----------	|-----------------------	|
| `id`         	| Bigint   	| not null, primary key 	|
| `user_id`    	| Bigint   	| not null, indexed     	|
| `game_id`    	| Bigint   	| not null, indexed     	|
| `created_at` 	| Date     	| not null              	|
| `Updated_at` 	| Date     	| not null              	|

