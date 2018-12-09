-------------------------------------------------
## `Users`
-----------------------------------------------
**column name**   | **data type** | **details**
------------------|---------------|--------------
`user_id`         |   integer     | not null, primary key    
`username`        |   string      | not null, indexed,  unique      
`email`           |   string      | not null, indexed, unique       
`password_digest` |   string      | not null    
`sessiontoken`    |   string      | not null, indexed,  unique  
`created_time`    |   datetime    | not null    
`updated_time`    |   datetime    | not null  

* index on `username`, `email`, `session_token`, `unique: true` 
* `has_many` `notebooks`

## `Notes`
-------------------------------------------------
**column name**   |  **data type** |**details**
------------------|----------|--------------
`note_id`         | integer  | not null, primary key          
`title`           | text     | not null, indexed             
`plain_txt_body`  | text     | not null, indexed           
`rich_txt_body`   | text     | not null                  
`created_time`    | datetime | not null                    
`updated_time`    | datetime | not null                      
`notebook_id`     | integer  | not null, foreign key 
`created_time`    | datetime | not null    
`updated_time`    | datetime | not null    

* index on `title`, `plain_txt_body`, `rich_txt_body`              
* `belongs_to` `notebook`

## `Notebooks`
-------------------------------------------------
**column name**   |  **data type** |**details**
----------------|-----------|--------------
`notebook_id`   | integer   | not null, primary key             
`name`          | string    | not null, indexed, unique                    
`user_id`       | integer   | not null, foreign key                    
`created_time`  | datetime  | not null                                 
`updated_time`  | datetime  | not null               

* index on `name`, `user_id`
* `belongs_to` `users`
* `has_many` `notes`

## `Tags`
-------------------------------------------------
**column name**   |  **data type** |**details**
----------------|-----------|--------------
`tag_id`        | integer   | not null, primary key, unique  
`user_id`       | integer   | not_null, foreign key                  
`tag_name`      | string    | not null, unique                           
`created_time`  | datetime  | not null                                 
`updated_time`  | datetime  | not null  

* index on `tag_name`

## `Tags_notes`
-------------------------------------------------
**column name**   |  **data type** |**details**
----------------|-----------|--------------
`id`            | integer   | not null, primary key, unique                     
`tag_id`        | integer   | foreign key, unique                                    
`note_id`       | integer   | not null, foreign key, unique                                 
`created_time`  | datetime  | not null                         
`updated_time`  | datetime  | not null                    

* index on `[tag_ig, note_id]` `unique: true`
* `tags` `has_many` `notes`
* `notes` `has_many` `tags`