# Database Schema


### Users

| column name| data type | details|
| ---- | ----- | ------|
| id | integer | not null. primary key|
| username | string | not null, indexed, unique|
| password_digest | string | not null |
| session_token| string | not null, indexed, unique|
| created_at | datetime | not null |
| updated_at | datetime | not null |


### Toys

| column name| data type | details      |
| ---- | ----- | ------|
|id | integer | not null, primary key |
|title | string | indexed, not null |
|about | text |  |
|toy_type | string | not null |
|price | integer | not null |
|image_url | string | not null |
|owner_id | integer | indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |


### Leasings

| column name| data type | details      |
| ---- | ----- | ------|
| id | integer | not null, primary key |
| start_date | string | not null |
| end_date | string | not null |
| toy_id| integer | not null, foreign key |
| leaser_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |