# **Betwxit Component Hierarchy with Wireframes**

## **Functional Component Hierarchy**
* `Root`
    * `App`
        * `NavBar`
        * `MainPage`
            * This will hold all other components

## **NavBar**
* `NavBar`
    * Components:
        * NavBarContainer
            * State: `session`
        * User Image
            * State: `session[currentUser]`

## Session
* `SessionFormContainer` + `SessionForm`
    * Route: `/#/signin` and `/#/signup`
    * State: `errors.login`


![Session Form](https://github.com/gabrieltal/betwixt/blob/master/docs/wireframes/session.png)

## Stories
* `StoryIndexContainer` + `StoryIndex`
    * Route: `/#`
    * State: `stories` and `users`
    * Components:
        * `StoryIndexItem`
            * State: `stories[:id]`, `users[:id]`
![Story Index](https://github.com/gabrieltal/betwixt/blob/master/docs/wireframes/index.png)

## Story Show
* `StoryShowContainer` + `Story Show`
    * Route: `/#/stories/:storyId
    * State: `stories[:id]`, `users[:id]`
    * Components:
        * `Likes` (has a like counter from story)
        * `UserInfo`
        * `CommentFormContainer` + `CommentsForm`
            * Route: `/#/stories/:storyId/comments/new
            * State: errors.comment_form
        * `CommentsContainer` + `Comments`
            * Route: `/#/stories/:storyId/comments
            * State: comments
![Story Show](https://github.com/gabrieltal/betwixt/blob/master/docs/wireframes/story_show.png)

## Story New/Edit
* `StoryFormContainer` + `StoryForm`
    * Route: `/#/stories/new`, `/#/stories/edit`
    * State: `errors.post_form`
![Create Story](https://github.com/gabrieltal/betwixt/blob/master/docs/wireframes/story_create.png)

## User Show
* UserProfileContainer
    * Route: `/#/users/:userId`
    * State: `users[:id]` and `stories[:id]`
    * Components (All users Storys, Comments and Liked Stories):
        * `StoryIndexContainer` 
        * `CommentsIndexContainer`
![User Show](https://github.com/gabrieltal/betwixt/blob/master/docs/wireframes/user_show.png)