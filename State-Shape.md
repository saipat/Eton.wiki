# State Shape
```JS
{
 entities: {
     users: {
        1: {    
           user_id: 1,
           username: 'bugs',
           email: 'bugs.bunny@icloud.com'
        }
        2: {
           user_id: 2,
           username: 'mrbean',
           email: 'mrbean.teddy@icloud.com'
        }
        3: {
           user_id: 2,
           username: 'scooby',
           email: 'scooby.doo@icloud.com'
        }
        4: {
           user_id: 4,
           username: 'shaggy',
           email: 'shaggy@icloud.com'
        }
    }
    notes: {
        11: {
            note_id: 11,
            title: 'find',
            plain_txt_body: 'look for clues',
            rich_txt_body: 'Look for CLUES',
            notebook_id: 21,
        }
        12: {
            note_id: 12,
            title: 'todos',
            plain_txt_body: 'eat scooby snacks',
            rich_txt_body: 'Eat Scooby Snacks',
            notebook_id: 22, 
        }
        13: {
            note_id: 13,
            title: 'todos',
            plain_txt_body: 'run from creepers',
            rich_txt_body: 'Run from Creepers',
            notebook_id: 22,
        }
        14:{
            note_id: 14,
            title: 'defaults',
            plain_txt_body: 'whatever!!',
            rich_txt_body: 'WhatEver!!',
            notebook_id: null,
        }
    }
    notebooks: {
        21: {
            name: 'Work Stuffs',
            user_id: 4
        }
        22: {
            name: 'Fun Time',
            user_id: 3
        }
        23: {
            name: 'Think',
            user_id: 4
        }
        24: {
            name: 'Sleep',
            user_id: 2
        }
    }
    tags: {
        31: {
            tag_id: 31,
            tag_name: 'fav'
            note_id: 11
        }
        32: {
            tag_id: 32,
            tag_name: 'fav'
            note_id: 13
        }
        33: {
            tag_id: 33,
            tag_name: 'snacks'
            note_id: 12
        }

    }
    tags_notes{
        41:{
            id: 41,
            tag_id: 31,
            note_id: 11
        }
        42:{
            id: 42,
            tag_id: 32,
            note_id: 13
        }
        43:{
            id: 43,
            tag_id: 33,
            note_id: 12
        }
    }
}
}
```