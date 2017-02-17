
## HTTP Methods for Handling Events
| Endpoint | Method | Action Executed |
| :------: | :----: | :-------------- |
| _/api/events_ | `GET` | Queries MongoDB to fetch all `Event` model records sorted in reverse chronological order |
| _/api/events_ | `POST` | Inserts a new `Event` model record to MongoDB |
|  |  |  |
| _/api/events/edit/:id_ | `GET` | Fetches the Mongo document with a an `_id` as specified by the `:id` `param` |
| _/api/events/edit/:id_ | `PUT` | Saves an existing Mongo document with updates from whatever data has been modified |
| _/api/events/edit/:id_ | `DELETE` | Drops the existing record having `_id` as specified by the `:id` `param` from Mongo |


