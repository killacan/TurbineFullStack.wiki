# Backend Routes

```ruby

namespace :api, defaults: { format: :json } do
	resources :users, only: [:create, :destory, :show, :edit] do
		resources :games, only: [:create, :destroy, :show, :edit]
		resources :reviews, only: [:create, :destory, :show, :edit]
	end
	resources :games, only: [:show, :index]
	resources :reviews, only: [:show]
	resource :session, only: [:create, :destroy, :show]
	
end

```

- Users
	- create, user creation
	- destory, user deletion
	- show, user show page/profile page
	- edit, where you can edit info about a user. 
	- Users/Games
		- be able to show all a users games
	- Users/Reviews
		- be able to show all the users reviews/specific user reviews
- Games
	- games/:gameId
		- shows a game
	- games
		- shows all games
- reviews
	- show a specific review. 