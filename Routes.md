# Routes

***
## HTML
* `GET / StaticPagesController#root`
***
## API Endpoints

### users
* `GET /api/users` - returns the user profile
* `POST /api/users` - sign up

### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### stories
* `GET /api/stories` - returns stories relevant to either user or non users (general stories, popular?, or followed user's stories up top along with other stories)
* `GET /api/stories/:id` - returns story
* `POST /api/stories` - creates a story
* `PATCH /api/stories/:id` - edit a story
* `DELETE /api/stories/:id` - remove a story

### likes
* `POST /api/stories/:story_id/likes` - like a story
* `DELETE /api/stories/:story_id/likes` - unlike a story

### comments
* `POST /api/stories/:id/comments` - creates new comment
* `DELETE /api/comments/:id` - deletes a comment

### follows
* `POST /api/users/:id/follows` - follows a user
* `DELETE /api/follows` - unfollows a user

***
Frontend Routes
* `/login`
* `/signup`
* `/feed` - story feed, homepage
* `/users/:userId` - user profile, allow access to new/edit story
* `/stories/new` - create a story
* `/stories/:storyId` - story show
* `/stories/:storyId/id/edit` - update a story