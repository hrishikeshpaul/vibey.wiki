Jul 22nd 2020
```js
/**
 * when the user logs in
 * add the user to the HOME_SOCKET (io.on('connection'))
 * 
 * REDIS = {
 *   room1: {
 *   },
 *   room2: {},
 *   ..
 * }
 * so that the user can see all the available rooms
 */

 const ROOM = {
  id: '',
  users: [/** list of user_ids */ ],
  song: {
  uri: '',
  name: '',
  },
  host_id: '',
  tags: [],
  description: ''
 }

/**
 * when user creates a room
 * ROOM = { name, tags, description }
 * 
 * Add room to REDIS
 * Add the user id to the room's users
 */
```