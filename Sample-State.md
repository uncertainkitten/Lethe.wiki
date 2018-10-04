```javascript
{
  entities: {
    servers: {
      1: {
        id: 1,
        name: 'Test Server'
        ownerId: 1,
        users: [1, 3]
        channels: [1, 2]
      },
      2: {
        id: 2,
        name: 'SQL Fun :)',
        ownerId: 3,
        users: [3]
        channels: [3, 4]
      },
    }
    channels: {
     1: {
       id: 1,
       name: 'test_channel',
       messages: [1, 4, 9]
       },
    2: {
       id: 2,
       name: 'general',
       messages: [2, 3]
       },
    3: {
       id: 3,
       name: 'tables',
       messages: [5, 6]
       },
    4: {
       id: 4,
       name: 'databases',
       messages: [7, 8]
       }
    messages: {
     1: {
       id: 1,
       author_id: 1
       body: "And we're live",
       edit_flag: false
       },
     2: {
       id: 2,
       author_id: 3
       body: "What, another channel?",
       edit_flag: true
       },
    3: {
       id: 3,
       author_id: 3
       body: "Can I #{SQL-- DROP TABLES users; SQL} here?",
       edit_flag: false
       },
     4: {
       id: 4,
       author_id: 3
       body: "Oh good, come to my server at this_link",
       edit_flag: true
       },
    5: {
       id: 5,
       author_id: 3
       body: "What about #{SQL-- SELECT password FROM users; SQL}?  Inquiring minds want to know",
       edit_flag: false
       },
    6: {
       id: 6,
       author_id: 1
       body: "Please stop trolling or I will test the Ban User feature",
       edit_flag: false
       },
    7: {
       id: 7,
       author_id: 3
       body: "#{SQL-- DROP_DATABASE *; SQL}",
       edit_flag: true
       },
    8: {
       id: 8,
       author_id: 1
       body: "I do sanitize my inputs >=[",
       edit_flag: false
       },
    9: {
       id: 9,
       author_id: 1
       body: "UserThree was banned for attempted SQL injection",
       edit_flag: false
       }
    users: {
      1: {
        id: 1,
        username: "Eris"
        messages: [1, 6, 8, 9]
      },
      3: {
        id: 3,
        username: "UserThree",
        messages: [2, 3, 4, 5, 7]
      }
    }
  }
}
```

Bonus Features (Emoji and Reacts, Friends and Blocks, Roles and Permissions, and Categories) will be added if I get that far