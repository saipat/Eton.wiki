-------------------------------------------------
`Users`
-----------------------------------------------
**column name**   | **data type** | **details**
-------------------------------------------------

`user_id`         |   integer     | not null, primary key    
`username`        |   string      | not null, indexed,  unique      
`email`           |   string      | not null, indexed, unique       
`password_digest` |   string      | not null    
`sessiontoken`    |   string      | not null, indexed,  unique  
`created_time`    |   datetime    | not null    
`updated_time`    |   datetime    | not null        

-------------------------------------------------
`Notes`
-------------------------------------------------
**column name**   |  **data type** |**details**
-------------------------------------------------
`note_id`         | integer  | not null, primary key          
`title`           | text     | not null, indexed             
`plain_txt_body`  | text     | not null, indexed           
`rich_txt_body`   | text     | not null                  
`created_time`    | datetime | not null                    
`updated_time`    | datetime | not null                      
`notebook_id`     | integer  | not null, foreign key 