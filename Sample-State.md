```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "user1",
        name: "Phil"
      },
      2: {
        id: 2,
        username: "user2"
        name: "Ice"
      },
      3: {
        id: 3,
        username: "user3"
        name: "USA"
      },
    },
    likes: {
      1: {
        id: 1,
        userId: 2,
        postId: 3
      },
      2: {
        id: 2,
        userId: 1,
        postId: 2
      }
    },
    comments: {
      1: {
        id: 1,
        userId: 2,
        postId: 1,
        body: "Nice one!"
      },
      2: {
        id: 2,
        userId: 3,
        postId: 2,
        body: "Nice view"
      },
      3: {
        id: 3,
        userId: 1,
        postId: 3,
        body: "I want to be there"
      }
    },
    followings: {
      1: {
        id: 1,
        followerId: 3,
        followeeId: 1
      },
      2: {
        id: 2,
        followerId: 1,
        followeeId: 2
      }
    },
    posts: {
      1: {
        id: 1,
        userId: 1,
        caption: "Banaue Rice Terraces"
      },
      2: {
        id: 2,
        userId: 3,
        caption: "Golden Gate Bridge"
      },
      3: {
        id: 3,
        userId: 2,
        caption: "Blue Lagoon"
      }
    }
  },
  errors: {
    signup: ["Username already taken"],
    login: ["Incorrect username/password"],
    comment: ["Comment cannot be blank"]
  },
  session: {
    currentUserId: 1
  }
};