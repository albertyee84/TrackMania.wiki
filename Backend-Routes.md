## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `Users`
* `GET /api/users` - obtains a list of users for assigning Tasks and reviewing stories
* `POST /api/users` -sign up
## `Session`
* `POST /api/session` -log in
* `DELETE /api/session` -log out
## `Projects`
* `GET /api/:userId/projects` -gets all projects for current user
* `POST /api/:userId/projects` -new project creation
## `Stories`
* `GET /api/:projectId/stories` -gets all stories for current project
* `POST /api/:projectId/stories` -new story for current project
* `PATCH /api/:projectId/stories/:id` -update story
* `DELETE /api/stories/id` -delete story
## `Followers`
* `POST /api/stories/story_id/followers` -follow a story
* `DELETE /api/stories/story_id/followers` -unfollow a story
## `Reviewers`
* `POST /api/stories/story_id/reviewers` -add reviewer to a story
* `DELETE /api/stories/story_id/reviews` -remove reviewer to a story