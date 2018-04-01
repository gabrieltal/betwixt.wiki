
    {   
       entities: {
          users: {
             21: {
                 id: 21,
                 username: "nice_guy",
                 image_url: "www.google.com/images/cute%doggie",
                 followers: [2, 3, 4, 5],
                 following: [3, 5, 6],
                 authored_stories: [12, 1, 3]
                 likes: [2, 3, 4]
             }
          }
          stories: {
             1: {
                id: 1,
                authorId: 21,
                title: "What coders do!",
                body: "I cry, I code, I conquer",
                likes: 10000,
                image_url: "www.google.com/images/cats/23"
                commentIds: [ 2, 3, 4 ],
                upload_date: Jan 01, 1001, 
             },
             2: {
                id: 2,
                authorId: 11,
                title: "What writers do!",
                body: "I cry, I write, I conquer",
                likes: 200,
                image_url: "www.google.com/images/cats/23"
                commentIds: [ 5, 8, 9 ],
                upload_date: Jan 01, 1001, 
             },
          },
          comments: {
             4: {
                id: 2,
                body: "yo good content!!!!",
                storyId: 2,
                userId: 21,
                upload_date: Jan 02, 1001
             }
          }
       },
       ui: {
          loading: true/false
       },
       session: {
          id: 21,
          username: "nice_guy",
          image_url: "https://google.com/images/cute%doggie"
       },
       errors: {
          login: ["Incorrect username/password combination"],
          post_form: ["Title/body cannot be blank"],
          comment_form: ["Body cannot be blank"]
       }
    }