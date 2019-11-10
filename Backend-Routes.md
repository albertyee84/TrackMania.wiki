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
* `GET /api/:userId/projects/:search` -gets all projects for current user that includes ":search" param
* `GET /api/:userId/projects/limited` -gets first 4 projects for current user
* `POST /api/:userId/projects` -new project creation
* `PATCH /api/:userId/projects/:id` -update project for archiving unarchiving
## `Stories`
* `GET /api/:projectId/stories` -gets all stories for current project
* `POST /api/:projectId/stories` -new story for current project
* `PATCH /api/:projectId/stories/:id` -update story
* `DELETE /api/stories/:id` -delete story
## `Followers`
* `POST /api/followers` -follow a story
* `DELETE /api/followers` -unfollow a story
## `Reviewers`
* `POST /api//reviewers` -add reviewer to a story
* `DELETE /api/reviews` -remove reviewer to a story