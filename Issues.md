## Session Token:
Team 3 If you are writing tests for controllers like `RoomsController`, which have the following:  
  
 `before_action :set_current_user`

You will need to include the following in your post/get request    

 `session: { session_token: @user.session_token }`

where @user is a Factory/Fixture generated user. Please see an example in **room_controller_spec.rb** at the top:

`post :create, params: {room_name: 'Test'}, session: {session_token: @user.session_token}`

You can also make a `before(:each)` containing a post/get with this session token in order to not worry about it in the actual test (example in the same file), but do note that this will lock the `session[]` hash with that token for some reason. I'm sure there's a way around it, but I don't know it currently.

## Routes:

if you are making new routes like: "piles/draw_cards", and you have the "resources :piles" tag, the new route should use the collection tag like so:

resources :piles { get "draw_cards", on:  :collection }

A bit more explanation:
resources :piles creates the route get "piles/:id" for the piles#show controller action. So, for some reason, "draw_cards" was being considered the :id instead of say 1. Thus, it was calling the show controller action instead of the draw_cards controller action. Be have caution when making routes

You can read more about it here: https://guides.rubyonrails.org/routing.html#adding-more-restful-actions