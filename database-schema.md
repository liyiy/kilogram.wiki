## users 
|column name   | data type  | details  |    
|---|---|---|
|  id |integer   |not null, primary key   |     
| username  |string   |not null, indexed   |        
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* index on username, unique: true
* index on session_token, unique: true 
## sessions 

## posts 
|column name   | data type  | details  |    
|---|---|---|
|  id |integer   |not null, primary key   |     
| image_url  |string   |not null, indexed   | 
|description|text||    
|poster_id   |integer   |not null, indexed, foreign key   |     
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* poster_id references users
* index on poster_id 
## likes 
|column name   | data type  | details  |    
|---|---|---|
|  id |integer   |not null, primary key   |     
| user_id  |integer   |not null, indexed, foreign key   |     
|post_id   |integer   |not null, indexed, foreign key   |     
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* user_id references users 
* post_id references posts 
* index on [:post_id, :user_id], unique: true 
* index on :user_id, unique: true 
## comments  
|column name   | data type  | details  |    
|---|---|---|
|  id |integer   |not null, primary key   |  
|body|text|not null   |
|parent_comment_id| integer | |
| user_id  |integer   |not null, indexed, foreign key   |     
|post_id   |integer   |not null, indexed, foreign key   |     
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* user_id references users 
* post_id references posts 
* index on [:post_id, :user_id], unique: true 
* index on :user_id, unique: true 
## follows
|column name   | data type  | details  |    
|---|---|---|
|  id |integer   |not null, primary key   |     
| follower_id  |integer   |not null, indexed, foreign key   |     
|followee_id   |integer   |not null, indexed, foreign key   |     
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* followers and followees reference users 