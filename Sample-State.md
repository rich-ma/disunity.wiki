```js
{
  entities: {
    users: {
      17: {
        id: 17,
        name: "Richard Ma",
        email: "richard@richard.io",
        username: "richma",
        avatarUrl: "https://static01.nyt.com/images/2014/09/02/dining/shakshuka/shakshuka-superJumbo-v2.jpg"
      },
      25: 
        id: 25,
        email: "Rob@rob.io",
        name: null,
        username: "robfarb2010",
        avatarUrl: "https://imgur.com/a/DzCCguv"
      }
    },

    messages: {
      1: {
        id: 1,
        authorId: 25,
        channelId: 3,
        content: "hey guys its me, rob"
      },
      2: {
        id: 1,
        authorId: 17,
        channelId: 11,
        content: "wow"
      }
    },

    channels: {
      11: {
        id: 11,
        adminId: 1,
        parentId:  null,
        type: 1, //dm
        name: "Richard, Rob DM",
        topic: "Whats for dinner?",
        avatarUrl: "https://cpb-us-e1.wpmucdn.com/blogs.providence.edu/dist/c/16/files/2017/11/chicken-26i5ptd.jpg",
        userLimit: 2,
        lastMessageId: 2
      },
      3: {
        id: 3,
        adminId: 17,
        parentId:  13,
        type: 3,
        name: "App Academy gaming",
        topic: "learning cs by day, pwning noobs by night",
        avatarUrl: "https://upload.wikimedia.org/wikipedia/commons/7/7e/Appacademylogo.png",
        userLimit: null,
        lastMessageId: 10
      }
    }

    friendships: {
      1: {
        id: 1,
        user1Id: 17,
        user2Id: 25
      }
    },

    channelMemberships: {
      1: {
        id: 1,
        userId: 17,
        channelId: 3
      },
       2: {
        id: 2,
        userId: 17,
        channelId: 11
      },
       3: {
        id: 3,
        userId: 25,
        channelId: 11
      },
       4: {
        id: 4,
        userId: 25,
        channelId: 3
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    messageForm: ["Message content cannot be blank"],
  },
  session: { currentUserId: 17 }
}
```