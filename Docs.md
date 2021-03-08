## User

### Model
```typescript
name: string;
email: string;
votes: string;
rooms: ObjectId<Room>[];;
```

### Routes

<details>
<summary><b>/login [POST]</b></summary>

Logs the user in via Spotify. Makes an entry into our database with specified model and the data given by spotify.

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
