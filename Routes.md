# Frontend Routes 

* /login 
* /index 
* /recipe/:recipe_id - show page for recipe 
* /recipe/new 
* /saved/:user_id - saved recpies page 


# Backend Routes 

Users 
* POST /api/users - create new user

Sessions 
* POST /api/session - login 
* DELETE /api/session - logout 

Recipes
* GET /api/recipes - recipe index view 
* GET /api/recipes/:recipe_id - display page for one recipe 
* POST /api/recpies - creates a recipe 
* POST /api/recipes/:recipe_id/comments - current users can post comment on recipe 
* PATCH /api/recipes/:recipe_id - edit a recipe 

Comments 
* POST - /api/comments - post a new comment 
* DELETE - /api/comments/:comment_id - deletes a comment 

Likes
* POST /api/likes - like a recipe 
* DELETE /apl/likes/:like_id - unlike a recipe 