# API-Routes

This web app uses the following API routes to dynamically update the page. 

## Events
* Any user may view Events and each Event's details. 

  * `GET /api/events`
  * `GET /api/events/:id`

* A logged in user may post a new Event, edit that Event, and delete that Event. 

  * `POST /api/events`
  * `PUT /api/events/:id`
  * `DELETE /api/events/:id`