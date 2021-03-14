## User

### Model
```typescript
name: string;
email: string;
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


<details>
<summary><b>/logout [POST]</b></summary>

Logs the user out. Clear cookies on client side as well as on server side. Route to the home page.

</details>


## Spotify
<details>
<summary><b>/playlists?limit={limit}&offset={offset} [GET]</b></summary>

Get all playlists of the user.

##### Query Param
```js
username: string;
```

##### Response - 200 [OK]
Returns all the playlists of user

##### Response 401 [BAD REQUEST]
Unauthenticated user
</details>

<details>
<summary><b>/playlists?id={playlist_id} [GET]</b></summary>

Get a specific playlists of the user. 

##### Query Param
```js
playlist_id: string;
```

##### Response - 200 [OK]
Returns a specific playlist

##### Response 401 [BAD REQUEST]
Unauthenticated user
</details>

<details>
<summary><b>/current [GET]</b></summary>

Get current state of the player (which song is playing and meta data related to that)

https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-information-about-the-users-current-playback

##### Response - 200 [OK]
Returns the current state of the player

##### Response 401 [BAD REQUEST]
Unauthenticated user
</details>


<details>
<summary><b>/search_playlist?query={string}[GET]</b></summary>

Search a playlist from the user's playlist. This function is going to be host when the user searches for a playlist in the expansion panel. Spotify doesn't have this so we will need to query all the playlists of the user and search in that. Remember, we can have a limit of 50 (max number of playlists we can retrieve from spotify), so if the search is unsuccessful we need to keep getting playlists from Spotify till none are left. That is when the search is unsuccessful.  

##### Response - 200 [OK]
Returns a list of playlists

##### Response 401 [BAD REQUEST]
Unauthenticated user
</details>



<details>
<summary><b>/play [PUT]</b></summary>

This route will play a new song on the specified device.

##### Query Params
- device_id
- song_uri to play

##### Response 
A successful request will return a 200 OK response code with a json payload that contains information about the currently playing track or episode and its context (see below). The information returned is for the last known state, which means an inactive device could be returned if it was the last one to execute playback.

When no available devices are found, the request will return a 200 OK response but with no data populated.

When no track is currently playing, the request will return a 204 NO CONTENT response with no payload.

If private session is enabled the response will be a 204 NO CONTENT with an empty payload.

##### Response 401 [BAD REQUEST]
Unauthenticated user
</details>


<details>
<summary><b>/toggle [PUT]</b></summary>

Toggles the play/pause of the current player

##### Query Params
- device_id

##### Response - 204 [OK]
No content

##### Response 401 [BAD REQUEST]
Unauthenticated user
</details>

<details>
<summary><b>/pause [PUT]</b></summary>

This route will pause the current song

##### Query Params
- device_id

##### Response - 204 [OK]
No content

##### Response 401 [BAD REQUEST]
Unauthenticated user
</details>


<details>
<summary><b>/next [POST]</b></summary>

This route will skip to next song in the queue

##### Response
A completed request will return a 204 NO CONTENT response code, and then issue the command to the player. Due to the asynchronous nature of the issuance of the command, you should use the Get Information About The User’s Current Playback endpoint to check that your issued command was handled correctly by the player.

If the device is not found, the request will return 404 NOT FOUND response code.

If the user making the request is non-premium, a 403 FORBIDDEN response code will be returned.
</details>


<details>
<summary><b>/prev [POST]</b></summary>

This route will skip to prev song in the queue

##### Response
A completed request will return a 204 NO CONTENT response code, and then issue the command to the player. Due to the asynchronous nature of the issuance of the command, you should use the Get Information About The User’s Current Playback endpoint to check that your issued command was handled correctly by the player.

If the device is not found, the request will return 404 NOT FOUND response code.

If the user making the request is non-premium, a 403 FORBIDDEN response code will be returned.
</details>

<details>


<summary><b>/seek?position={position_ms} [PUT]</b></summary>

Seeks to the given position in the user’s currently playing track.

##### Response
A completed request will return a 204 NO CONTENT response code, and then issue the command to the player. Due to the asynchronous nature of the issuance of the command, you should use the Get Information About The User’s Current Playback endpoint to check that your issued command was handled correctly by the player.

If the device is not found, the request will return 404 NOT FOUND response code.

If the user making the request is non-premium, a 403 FORBIDDEN response code will be returned.
</details>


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
score: number;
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
```typescript
name: string;
score: number;
```

##### Response - 201 [OK]
Return the newly created tag object.
```typescript
name: string;
score: number;
```

##### Response 400 [BAD REQUEST]
Invalid tag name (missing/invalid length)
```
{ error: Tag name required" }
OR
{ error: "Tag name exceeded maximum length" }
```


##### Response 401 [BAD REQUEST]
```
{ error: "Unauthorized" }
```
</details>