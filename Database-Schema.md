# Schema Information
## users
 | column name     | data type | details                        |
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
| upload_date      | datetime  | not null                                   |
 
## comments 
| column name      | data type | details                                    |
|------------------|-----------|--------------------------------------------|
| id               | integer   | not null, primary key                      |
| body             | text      | not null                                   |
| story_id         | integer   | not null(foreign key - stories), indexed   |
| author_id        | integer   | not null(foreign key - users), indexed     |
| upload_date      | datetime  | not null                                   |

## likes
| column name      | data type | details                                    |
|------------------|-----------|--------------------------------------------|
| id               | integer   | not null, primary key                      |
| user_id          | integer   | not null, (foreign key - users), indexed   |
| story_id         | integer   | not null, (foreign key - stories), indexed |

## follows
| column name      | data type | details                                    |
|------------------|-----------|--------------------------------------------|
| id               | integer   | not null, primary key                      |
| follower_id      | integer   | not null, (foreign key - users), indexed   |
| following_id     | integer   | not null, (foreign key - users), indexed   |

## bonus: tags
| column name      | data type | details                                     |
|------------------|-----------|---------------------------------------------|
| tag              | string    | not null                                    |

## bonus: tagging
| column name      | data type | details                                     |
|------------------|-----------|---------------------------------------------|
| id               | integer   | not null, primary key                       |
| story_id         | integer   | not null, (foreign key - stories), indexed  |
| tag_id           | integer   | not null, (foreign key - tags), indexed     |