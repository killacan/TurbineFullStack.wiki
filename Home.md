# Turbine Wiki

Welcome to the TurbineFullStack wiki!

Turbine is going to be a clone of Steam.

This Steam clone is going to have the following functionality:

1. ## Hosting on Heroku
2. ## New Account Creation, Login, and Demo Login
	- Users will be able to create an account and sign in. 
	- Users will be able to log in to a dummy account to view the website as if signed in without creating an account. 
	- Users will not be able to post games or reviews without an account. 
	- Users should also be able to add friends.
3. ## Buying Games
	- Arguable one of the most important features other than being able to sign in. Website will have an almost functional purchase features, complete with a cart and everything leading up to checkout. 
4. ## User Reviews
	- Users will be able to leave reviews of a game, and there will be a scoring system based on total reviews. 
		- This hopefully will be separated by recent reviews, and all time. 
5. ## User Account customization
	- Users should be able to set a profile photo, and a description. 
6. ## Posting games. 
	- lastly users should be able to post their own games for the website (after approval) to be sold to other users. 
7. ## Production Readme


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