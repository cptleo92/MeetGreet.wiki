```js
{
  entities: {
    users: {
      1: {
        id: 1,
        fname: "Joe",
        lname: "Schmoe",
        location: "NYC",
        birthdate: 02/02/88,
        description: "New to the city and love sports!",
        email: "joe@schmoe.com",
        password_digest: [HIDDEN]
        session_token: [HIDDEN]
      },
      2: {
        id: 2,
        fname: "Helen",
        lname: "Melon",
        location: "Canada",
        email: "helen@melon.com",
        password_digest: [HIDDEN],
        session_token: [HIDDEN]
      },
      3: {
        id: 3,
        fname: "This",
        lname: "That",
        email: "this@that.com",
        password_digest: [HIDDEN],
        session_token: [HIDDEN]
      },
      4: {
        id: 4,
        fname: "Leo",
        lname: "Excellent",
        email: "247amazing@gmail.com",
        password_digest: [HIDDEN],
        session_token: [HIDDEN]
      },
    },
    groups: {
      1: {
        id: 1,
        title: "NYC's Finest Dining Squad",
        public: true,
        location: "NYC",
        city: "NYC",
        state: "NY",
        country: "United States",
        description: "Love fine dining? Want to meet new people? Join us! Olive Garden every Thursday!"
      },
      2: {
        id: 2,
        title: "Play Solitaire Together",
        public: false,
        location: "Online",
        description: "We get together on the weekend to play solitaire together"
      }
    },
    events: {
      1: {
        id: 1,
        group_id: 1,
        host_id: 4,
        title: "Olive Garden Thursdays",
        description: "Come and join us for free breadsticks and good pasta!",
        location: "Times Square Olive Garden",
        city: "NYC",
        state: "NY",
        country: "United States",
        start_time: 03/14/22 7:00 PM,
        end_time: 03/14/22 9:00 PM,
        public: true,
        capacity: 40
      },
      2: {
        id: 2,
        group_id: 2,
        host_id: 2,
        title: "Minesweeper Monday",
        description: "I know this is a solitaire group, but why don't we try something new this time?",
        location: "Online"
        start_time: 03/21/22 5:30 PM,
        end_time: 03/21/22 6:30 PM,
        public: false
      }
    },
    posts: {
      1: {
        id: 1,
        author_id: 4,
        body: "Can't wait to eat at olive garden again!",
        postable_id: 1,
        postable_type: "event",        
      },
      2: {
        id: 2,
        author_id: 1,
        body: "Yeah!",
        parent_id: 1,
        postable_id: 1,
        postable_type: "event",        
      },
      3: {
        id: 3,
        author_id: 2,
        body: "full already? sad :(",
        postable_id: 1,
        postable_type: "event",        
      },
      4: {
        id: 4,
        author_id: 3,
        body: "where can i find deck of cards thx",
        postable_id: 2,
        postable_type: "group",        
      },
      5: {
        id: 5,
        author_id: 3,
        body: "nvm i figured it out",
        parent_id: 4,
        postable_id: 2,
        postable_type: "group",        
      },
    },
    topics: {
      1: {
        id: 1,
        name: 'Sports'
      },
      2: {
        id: 2,
        name: 'Music'
      },
      3: {
        id: 3,
        name: 'Solitaire'
      },
      4: {
        id: 4,
        name: 'Online'
      },
      5: {
        id: 5,
        name: 'Food'
      },
      6: {
        id: 6,
        name: 'Olive Garden'
      },

    },
  },
  session: {
    currentUserId: null
  },
  errors: {
    session: {
      ["Invalid credentials"]
    },
    users: {
      ["Password can't be blank", "Email is already taken"]
    }
  },
  ui: {
    loading: false,
    filters: {
      type: EVENTS/GROUPS // different search pages 
      search: {
        query: "food times square",
        location: "NYC",
        startDay: "Thursday"
      }      
    }
  }

}
```