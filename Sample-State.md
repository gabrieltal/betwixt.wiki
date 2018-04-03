
    {   
       entities: {
          users: {
             21: {
                 id: 21,
                 username: "nice_guy",
                 imageUrl: "www.google.com/images/cute%doggie",
                 followers: [2, 3, 4, 5],
                 following: [3, 5, 6],
                 authoredStories: [12, 1, 3]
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
                imageUrl: "www.google.com/images/cats/23"
                commentIds: [ 2, 3, 4 ],
                uploadDate: Jan 01, 1001, 
             },
             2: {
                id: 2,
                authorId: 11,
                title: "What writers do!",
                body: "I cry, I write, I conquer",
                likes: 200,
                imageUrl: "www.google.com/images/cats/23"
                commentIds: [ 5, 8, 9 ],
                uploadDate: Jan 01, 1001, 
             },
          },
          comments: {
             4: {
                id: 2,
                body: "yo good content!!!!",
                storyId: 2,
                userId: 21,
                uploadDate: Jan 02, 1001
             }
          }
       },
       ui: {
          loading: true/false
       },
       session: {
          id: 21,
          username: "nice_guy",
          imageUrl: "https://google.com/images/cute%doggie"
       },
       errors: {
          login: ["Incorrect username/password combination"],
          postForm: ["Title/body cannot be blank"],
          commentForm: ["Body cannot be blank"]
       }
    }