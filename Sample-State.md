```javascript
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
    servers: {
      4: {
        id: 4,
        adminId: 17,
        name: "App Academy gaming",
        topic: "learning cs by day, pwning noobs by night",
        iconUrl: "https://upload.wikimedia.org/wikipedia/commons/7/7e/Appacademylogo.png",
      }
    }
    channels: {
      11: {
        id: 11,
        serverId:  null,
        type: 1, //dm
        name: "Richard, Rob DM",
        userLimit: 2,
        lastMessageId: 2
      },
      3: {
        id: 4,
        serverId:  4,
        type: 3, //general
        name: "a/A general chat",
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
  ui: { loading: true/false},
  errors: {
    userErrors: ['Incorrect username/password combination'],
    sessionErrors: ['Message content cannot be blank'],
    serverErrors: ['server name can\'t be blank'],
    channelErrors: ['channel name can\'t be blank'],
    messageErrors: ['message body can\'t be blank'],
    friendshipsErrors: ['users are already friends'],
    channelMembershipErrors: ['User is already in the channel']
  },
  session: { currentUserId: 17 }
}```