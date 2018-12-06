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
`notebook_id`     | integer  | foreign key 

-------------------------------------------------

`Notebook`
-------------------------------------------------
**column name**   |  **data type** |**details**
-------------------------------------------------
`notebook_id`   | integer   | not null, primary key              
`name`          | string    | not null, indexed, unique                          
`user_id`       | integer   | not null, foreign key                  
`created_time`  | datetime  | not null                   
`updated_time`  | datetime  | not null        
             
-------------------------------------------------


`Tags`
-------------------------------------------------
**column name**   |  **data type** |**details**
-------------------------------------------------
`tag_id`        | integer   | not null, primary key, unique               
`tag_name`      | string   | not null, unique                                                
`created_time`  | datetime  | not null                               
`updated_time`  | datetime  | not null   
          
-------------------------------------------------


`Tags_note`
-------------------------------------------------
**column name** |**data type** |**details**         
-------------------------------------------------
`tag_id`        | integer   | not null, foreign key, unique                       
`note_id`       | integer   | not null, foreign key, unique                   
`created_time`  | datetime  | not null                                                         
`updated_time`  | datetime  | not null      




**Associations**       
      
users has many notebooks.

note belongs to notebooks.
note has many tags.

notebook has many notes.
notebook belongs to a user.

tags has many notes.



                     
 



