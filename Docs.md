## User

### Model
```typescript
name: string;
email: string;
votes: string;
rooms: ObjectId<Room>[];
likes: ObjectId<User>[];
```

### Routes

<details>
<summary><b>/login [POST]</b></summary>

<small>Logs the user in via Spotify. Makes an entry into our database with specified model and the data given by spotify.</small>

##### Response - 200 [OK]
If user authenticates. Return the user object

##### Response 400 [BAD REQUEST]
If the user cannot authenticate
</details>


## Spotify


## Room

### Model
```typescript
name: string; (required)
description: string;
host: ObjectId; (required)
tags: ObjectId<Tag>[];
start: Time;
end: Time;
logs: ObjectId<Log>[];
maxUsers: number;
```


## Log
### Model
```typescript
timestamp: Date;
eventMessage: string;
eventType: SONG | BROADCAST | USER_ENTER | USER_LEAVE | CREATE_ROOM | CLOSE_ROOM | UPVOTE | DOWNVOTE;
```

## Tag

### Model
```typescript
name: string;
```

### Routes
<details>
<summary><b>/tag?name={name} [GET]</b></summary>

Gets a tag with a specified name. If the tag isn't present, makes a new object and stores it. 

##### Query Param
```js
name: string;
```

##### Response - 200 [OK]
Returns the found tag.

##### Response - 201 [OK]
Return the newly created tag object.

##### Response 401 [BAD REQUEST]
Unauthenticated user
</details>