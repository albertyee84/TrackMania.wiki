Our Components are organized as follows:
* `Root`
    * `App`
        * `Navbar`
        * (main component)
        * `Footer`
The following routes defined in `App`, will render components in the "main component" section between the `Navbar` and `Footer`.

* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/projects`
    * `ProjectIndex`
        * `ProjectIndexItem`
* `/projects/new`
    * `ProjectForm`
* `/projectId/stories`
    * `StoriesIndex`
        * `StoriesIndexItem`
* `/projectId/stories/new`
    * `StoriesForm`
* `/projectId/stories/edit`
    * `StoriesForm`
