## Home page and User authentication
* `/`        -  Splash or Home page
* `/login `  -  SessionForm
* `/signup`  -  SessionForm

## Note Component
* `/notes `                      -  List of all `Notes`
    * `/:id`                     -  Show, Update and Delete a `Note`
    * `/notebooks/:notebook_id`  -  List of `Notes` for the specific `notebook_id`
    * `/tags/:tag_id `           -  List of `Notes` for specific `tag_id`
    * `/new `                    -  Create a new `Note`

## NoteBook Component
* `/notebooks `        -  List of all `Notebooks` and the count of notes
    * `/new`           -  Creates a new `Notebook`
    * `/:id`           -  Update(Rename) and Delete a `Notebook`

## Tags Component
* `/tags`                   -  List of all `Tags` in alphabetical order and its count
    * `/:id `               -  Delete a `Tag`