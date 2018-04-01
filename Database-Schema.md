## users
 |column name      | data type | details                        |
 |-----------------|-----------|--------------------------------|
 | id              | integer   | not null, primary key          |
 | username        | string    | not null, indexed, unique      |
 | image_url       | string    | not null                       |
 | password_digest | string    | not null                       |
 | session_token   | string    | not null, indexed              |

## stories
| column name      | data type | details                                    |
|------------------|-----------|--------------------------------------------|
| id               | integer   | not null, primary key                      |
| body             | text      | not null                                   | 
| title            | string    | not null                                   |
| image_url        | string    |                                            |
| author_id        | integer   | not null(foreign key - users), indexed     |
| created_at       | datetime  | not null                                   |
 
## comments 