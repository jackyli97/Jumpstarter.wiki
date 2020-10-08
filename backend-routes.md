 # Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

**`users`**

* `GET /api/users/` - for the User Search feature

* `GET /api/users/id` - returns a users projects

* `POST /api/users`-sign up

**`session`**

* `POST /api/session`-log in

* `DELETE /api/session`-log out

**`projects`**

* `GET /api/projects`- for the Product Search feature

* `GET /api/projects/id`- returns a project

* `POST /api/projects`- creates a new project

* `PATCH /api/projects/id`- updates a new project

* `DELETE /api/projects/id`- deletes a project

**`comments`**

* `GET /api/projects/:project_id/comments`- returns relevant comments (filtered by data/params)

* `POST /api/projects/:project_id/rewards`- creates a new comment

* `PATCH /api/projects/:project_id/comments/id`- updates a comment

* `DELETE /api/projects/:project_id/comments/id`- deletes a comment


**`rewards`**

* `GET /api/projects/:project_id/rewards`- returns relevant rewards (filtered by data/params)

* `GET /api/projects/:project_id/rewards/id`- returns a reward

* `POST /api/projects/:project_id/rewards`- creates a new reward

* `PATCH /api/projects/:project_id/rewards/id`- updates a reward

* `DELETE /api/projects/:project_id/rewards/id`- deletes a reward

**`categories`**

* `GET /api/categories`- for the Category Search feature

* `GET /api/category/id`- returns a category

**`backings`**

* `GET /api/projects/:project_id/backings`- returns relevant backings (filtered by data/params)

* `GET /api/projects/:project_id/backings/id`- returns a backing

* `POST /api/projects/:project_id/backings`- creates a new backing

* `PATCH /api/projects/:project_id/backings/id`- updates a backing

* `DELETE /api/projects/:project_id/backings/id`- deletes a backing
