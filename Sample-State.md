```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "just got a new puppy!!",
        post_show_url: "https://meet_baby_wonton.png",
        author_id: 3,
        likes: 10,
      },
      2: {
        id: 2,
        body: "practice makes perfect, getting much better!",
        post_show_url: "https://choreography_week_2.mov",
        author_id: 1,
        likes: 50,
      },
      3: {
        id: 3,
        body: "this song will always make me smile...",
        post_show_url: "https://marry_the_night.mp3",
        author_id: 7,
        likes: 2,
      },
      4: {
        id: 4,
        body: "I love me some tacos, yummy!!",
        post_show_url: "https:://tacos_4_life.png",
        author_id: 4,
        likes: 8,
      },
      5: {
        id: 5,
        body: "current mood... can wait for friday",
        post_show_url: "https://overworked_owl.gif",
        author_id: 13,
        likes: 23,
      },
    },
    users: {
      1: {
        id: 1,
        username: "helenasky93"
        
      },
      2: {
        id: 2,
        username: "kaufman413"
        
      },
      3: {
        id: 3,
        username: "olbaid",
      },
    },
    comments: {
      1: {
        id: 1,
        body: "can relate",
        post_id: 3,
        user_id: 6,
      },
      2: {
        id: 2,
        body: "OMG Congratulations!!",
        post_id: 7,
        user_id: 2,
      },
      3: {
        id: 3,
        body: "I would die for that pupper",
        post_id: 20,
        user_id: 9,
      }
   },
    postLikes: {
      1: {
        user_id: 3,
        post_id: 5
      }
      2: {
        user_id: 10,
        post_id: 6
      }
   }
    },
    
  ui: {
    loading: true / false
  },
  errors: {
    login: ["Invalid login credentials"],
    posts: ["posts cannot be empty"],
  },
  session: { currentUserId: 5 }  
}
```