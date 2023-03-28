```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: 'Kevin',
                lastName: 'Chan',
                email: 'kevinchan@gmail.com'
            },
            2: {
                id: 2,
                firstName: 'Andrew'
                lastName: 'Chen',
                email: 'andrewchen@gmail.com'
            }
        },
        posts: {
            1: {
                id: 1,
                body: 'start working at Google!',
                author_id: 1
            }
        },
        comments: {
            1. {
                id: 1,
                body: 'Congrats!',
                commenter_id: 2,
            }
        },
        likes: {
            1. {
                id: 1,
                likerId: 2,
                postId: 1,
            }
        }
    },
    errors: {
        login: ["Incorrect email/password combination"],
        post: ["body cannot be blank"],
      },
      session: { currentUserId: 1 }
}
```