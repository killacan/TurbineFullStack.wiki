# Backend Routes

```ruby

namespace :api, defaults: { format: :json } do
	resources :users, only: [:create, :destory, :show, :edit] do
		resources :games, only: [:create, :destroy, :show, :edit]
		resources :reviews, only: [:create, :destory, :show, :edit]
	end
	resources :games, only: [:show]
	resources :reviews, only: [:show]
	resource :session, only: [:create, :destroy, :show]
	
end

```