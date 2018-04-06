# Schema Information
## users
 | column name     | data type | details                        |
 |-----------------|-----------|--------------------------------|
 | id              | integer   | not null, primary key          |
 | username        | string    | not null, indexed, unique      |
 | image_url       | string    |                      |
 | bio             | string    |                      |
 | created_at      | date      |                      |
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

* Foreign Key
    * author_id
         * References Users Table

## comments 
| column name      | data type | details                                    |
|------------------|-----------|--------------------------------------------|
| id               | integer   | not null, primary key                      |
| body             | text      | not null                                   |
| story_id         | integer   | not null(foreign key - stories), indexed   |
| author_id        | integer   | not null(foreign key - users), indexed     |
| upload_date      | datetime  | not null                                   |

* Foreign Keys 
    * Story_id
        * references stories table
    * Author_id
        * references users table
## likes
| column name      | data type | details                                    |
|------------------|-----------|--------------------------------------------|
| id               | integer   | not null, primary key                      |
| user_id          | integer   | not null, (foreign key - users), indexed   |
| story_id         | integer   | not null, (foreign key - stories), indexed |
* Likes is a Joins Table Connects Users and the Story table to connect users and the stories they like
* Foreign keys
     * user_id
          * references users table
     * story_id
          * references stories table

## follows
| column name      | data type | details                                    |
|------------------|-----------|--------------------------------------------|
| id               | integer   | not null, primary key                      |
| follower_id      | integer   | not null, (foreign key - users), indexed   |
| following_id     | integer   | not null, (foreign key - users), indexed   |
* Follows is a Joins table connecting users with users, follower_id representing a user and the following_id representing the user they are following
* Foreign keys 
    * follower_id
         * references users table
    * following_id
         * references users table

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

* Foreign Keys
     * story_id
         * references stories table
     * tag_id
         * references tags table