### **HTML**
* `GET /` `StaticPagesController#root`

### **API Endpoints**

## `users`

* `POST /api/users` - Sign up new users

## `session`

* `POST /api/session`  - Log in
* `DLETE /api/session` - Log out

## `notes`

* `GET /api/notes`        - Returns a list of all notes written by the user        
* `GET /api/notes/:id`    - Will return the specific note by id            
* `POST /api/notes`       - Creates a new note                  
* `PATCH /api/notes/:id`  - Edits the specified note                       
* `DELETE /api/notes/:id` - Deletes the specified note                   

## `notebooks`

* `GET /api/notebooks`        - Returns a list of all notebooks written by the user               
* `GET /api/notebooks/:id`    - Will return the specific notebook by id plus all the notes associated with this notebook  
* `POST /api/notebooks`       - Creates a new notebook                            
* `PATCH /api/notebooks/:id`  - Edits the specified notebook                         
* `DELETE /api/notebooks/:id` - Deletes the specified notebook                          

## `tags`

* `GET /api/tags`        - Return all tags made by the user inthe alphabetical order                  
* `GET /api/tags/:id`    - Return the specific tag and all notes associated with it                   
* `POST /api/tags`       - Creates a new tag                                      
* `DELETE /api/tags/:id` - Deletes a tag                      

(As users cannot edit a tag in Evernote, I am not adding the edit(PATCH) route for tags.)