# State Shape
```JS
{
    entities: {
        users: {
            1: {    
                id: 1,
                username: 'bugs',
                email: 'bugs@icloud.com'
            }
            2: {
                id: 2,
                username: 'mrbean',
                email: 'mrbean.teddy@icloud.com'
            }
            3: {
                id: 2,
                username: 'scooby',
                email: 'scooby.doo@icloud.com'
            }
            4: {
                id: 4,
                username: 'shaggy',
                email: 'shaggy@icloud.com'
            }
        }
        notes: {
            11:{
                id: 11,
                title: "Bugs cartoon",
                notebook_id: 21,
                plain_txt_body: "bugs is best known for his Starring roles in the Looney Tunes and Merrie Melodies series of animated short films, produced by barner bros.",
                rich_txt_body: "Bugs is best known for his <strong>Starring</strong> roles in the <b>Looney Tunes</b> and <b>Merrie Melodies</b> series of animated short films, produced by Warner Bros.",
            }
            12:{
                id: 12,
                title: "Hilarious Mr.Bean",
                notebook_id: 22,
                plain_txt_body: "The humour largely comes from his original (and often absurd) solutions to problems and his total disregard for others when solving them, his pettiness and occasional malevolence.",
                rich_txt_body: "<p>The humour largely comes from his original (and often absurd) solutions to problems and his <i>total disregard</i> for others when solving them, his pettiness and occasional malevolence.</p>",
            }
            13:{
                id: 13,
                title: "Scooby and Shaggy",
                notebook_id: 21,
                plain_txt_body: "Maybe we can dig up some answers to this mystery! Let’s split up gang.",
                rich_txt_body: "<h3>Maybe we can dig up some answers to this <b>mystery!</b> Let’s split up gang.</h3>",
            }
            14:{
                id: 11,
                title: "Bugs cartoon",
                notebook_id: 23,
                plain_txt_body: "My favorite cartoon of all times.",
                rich_txt_body: "My <strong>favorite cartoon</strong> of all times.",
            }
        }
        notebooks: {
            21: {
                id: 21,
                name: 'Cartoons',
                user_id: 1
            }
            22: {
                id: 22,
                name: 'Fun Time',
                user_id: 2
            }
            23: {
                id: 23
                name: 'Think',
                user_id: 3
            }
        }
        tags: {
            31: {
                id: 31,
                user_id: 1,
                tag_name: 'bean'
            }
            32: {
                id: 32,
                user_id: 2,
                tag_name: 'scooby'
            }
            33: {
                id: 33,
                user_id: 1,
                tag_name: 'mystery'
            }
            34: {
                id: 34,
                user_id: 1,
                tag_name: 'bugs'
            }
        }
        tags_notes{
            41:{
                id: 41,
                tag_id: 31,
                note_id: 12
            }
            42:{
                id: 42,
                tag_id: 32,
                note_id: 13
            }
            43:{
                id: 43,
                tag_id: 33,
                note_id: 13
            }
            44:{
                id: 44,
                tag_id: 34,
                note_id: 14
            }
        }
    }
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"]
    },
    session: { 
        currentUserId: 1 
    }
}
```