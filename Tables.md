## Tables 

- Table for users

```markdown
| `id`              	| Bigint 	| not null, primary key              	|
|-------------------	|--------	|------------------------------------	|
| `username`        	| String 	| not null, uniqueness true, indexed 	|
| `password_digest` 	| String 	| not null                           	|
| `email`           	| String 	| not null, uniqueness true          	|
| `session_token`   	| String 	| not null, uniqueness true, indexed 	|
| `created_at`      	| Date   	| not null                           	|
| `Updated_at`      	| Date   	| not null                           	|
```
- Table for Games

```markdown
| `id`          	| Bigint 	| not null, primary key              	|
|---------------	|--------	|------------------------------------	|
| `game name`   	| String 	| not null, uniqueness true, indexed 	|
| `uploader_id` 	| Bigint 	| not null                           	|
| `created_at`  	| Date   	| not null                           	|
| `Updated_at`  	| Date   	| not null                           	|
```
- Table for Reviews

```markdown
| `id`          	| Bigint 	| not null, primary key 	|
|---------------	|--------	|-----------------------	|
| `body`        	| String 	| not null              	|
| `reviewer_id` 	| Bigint 	| not null, indexed     	|
| `created_at`  	| Date   	| not null              	|
| `Updated_at`  	| Date   	| not null              	|
```