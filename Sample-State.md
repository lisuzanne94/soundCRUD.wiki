```
{
    entities: {
        users: {
            12: {
                id: 12,
                username: "cerealfirst",
                email: "cereal@milk.com"
            },
            23: {
                id: 23,
                username: "ilovepotatoes",
                email: "spud@potatoes.com"
            },
            99: {
                id: 99,
                username: "teddypup",
                email: "teddy@labradors.com"
            }
        },
        tracks: {
            2: {
                id: 2,
                title: "Shiki No Uta",
                uploader_id: 12
            },
            35: {
                id: 35,
                title: "Numb",
                uploader_id: 37
            },
            76: {
                id: 76,
                title: "Rolling Star",
                uploader_id: 91
            }
        },
        comments: {
            5: {
                id: 5,
                body: "lOvE tHiS sOnG!!"
                commenter_id: 23,
                track_id: 57
            },
            55: {
                id: 55,
                body: "Best song from Bleach, hands down."
                commenter_id: 6,
                track_id: 76
            },
            89: {
                id: 89,
                body: "tbt!!!",
                commenter_id: 88,
                track_id: 2
            }
        }
    },
    ui: {
        loading: false,
        continuousPlayer: true
    }
    session: {
        currentUserId: 12
    },
    errors: {
        login: ["Check your login credentials and try again."],
        trackForm: ["Title cannot be blank."],
        comment: ["Comment cannot be empty."]
    }
}
```