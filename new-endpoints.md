# REST API Architecture

**Base URL:** `https://api.olive.app/api`
**Authentication:** Bearer token in Authorization header
**Date Format:** ISO 8601
**ID Format:** String (MongoDB ObjectIds)

---

## Authentication (`/auth`)
*Public endpoints - no authentication required*

- `POST /api/auth/signup` - Create new account
  ```json
  {
    "type": "email" | "phone",
    "email": "string",
    "password": "string",
    "phone": "string",
    "name": "string"
  }
  ```

- `POST /api/auth/login` - Login with credentials
  ```json
  {
    "type": "email" | "phone" | "oauth",
    "email": "string",
    "password": "string",
    "phone": "string",
    "provider": "google" | "apple" | "facebook",
    "device_token": "string"
  }
  ```
  **Response:** `TokenResponse | OtpResponse`

- `POST /api/auth/verify` - Verify account with OTP
  ```json
  {
    "type": "email" | "phone",
    "email": "string",
    "phone": "string",
    "code": "string",
    "fcmToken": "string"
  }
  ```

- `POST /api/auth/refresh` - Refresh access token
- `POST /api/auth/logout` - End session
- `POST /api/auth/forgot-password` - Request password reset
  ```json
  {
    "email": "string"
  }
  ```

- `POST /api/auth/reset-password` - Reset password
  ```json
  {
    "token": "string",
    "password": "string"
  }
  ```

- `DELETE /api/auth/account` - Delete account
  ```json
  {
    "reason": "string"
  }
  ```

---

## Current User (`/me`)
*All endpoints require authentication*

- `GET /api/me` - Get current user profile
  **Response:** `CurrentUser`
  ```json
  {
    "id": "string",
    "name": "string",
    "email": "string",
    "phone": "string",
    "avatar": "string",
    "birthday": "string",
    "gender": "string",
    "ethnicity": ["string"],
    "location": {
      "city": "string",
      "country": "string",
      "coordinates": {
        "lat": "number",
        "lng": "number"
      }
    },
    "posts": ["Post"],
    "membership": "Membership",
    "comment_count": "number",
    "super_comment_count": "number"
  }
  ```

- `PATCH /api/me` - Update profile
  **Request:** `Partial<CurrentUser>`
  **Response:** `CurrentUser`

- `PUT /api/me/location` - Update location
  ```json
  {
    "lat": "number",
    "lng": "number",
    "cityName": "string",
    "countryName": "string"
  }
  ```

- `POST /api/me/photos` - Upload photos
  **Request:** `FormData`
  **Response:** `CurrentUser`

- `DELETE /api/me/photos/:photoId` - Delete photo
- `PUT /api/me/photos/reorder` - Reorder photos
  ```json
  {
    "photos": [
      {
        "id": "string",
        "order": "number"
      }
    ]
  }
  ```

- `PUT /api/me/photos/:photoId/main` - Set main photo

---

## Users (`/users`)

- `GET /api/users/:userId` - View public profile
  **Response:** `PublicProfile`
  ```json
  {
    "id": "string",
    "name": "string",
    "avatar": "string",
    "birthday": "string",
    "gender": "string",
    "ethnicity": ["string"],
    "location": {
      "city": "string",
      "country": "string"
    },
    "posts": ["Post"]
  }
  ```

- `POST /api/users/:userId/block` - Block user
  ```json
  {
    "context": "match" | "chat" | "swipe" | "feed"
  }
  ```

- `DELETE /api/users/:userId/unblock` - Unblock user
- `POST /api/users/:userId/report` - Report user
  ```json
  {
    "reason": "string",
    "details": "string"
  }
  ```

---

## Feed (`/feed`)

- `GET /api/feed` - Get home feed
  **Query Parameters:**
    - `page`: number (default: 1)
    - `limit`: number (default: 20)
    - `sortBy`: "recent" | "popular" | "nearby"
    - `filterBy`: "all" | "matches" | "liked" | "following"

  **Response:**
  ```json
  {
  "user": {
    "id": "user_456",
    "name": "Sarah Johnson",
    "age": 28,
    "avatar": "https://cdn.olive.app/avatars/user_456.jpg",
    "location": {
      "city": "Los Angeles",
      "country": "USA",
      "distance": 5.2
    },
    "religion": "Spiritual"
  },
  "post": {
    "id": "post_789",
    "media": {
      "type": "photo",
      "url": "https://cdn.olive.app/posts/post_789.jpg",
      "thumbnailUrl": "https://cdn.olive.app/posts/post_789_thumb.jpg"
    },
    "caption": "Sunday vibes at the beach 🌊",
    "createdAt": "2024-01-15T14:30:00Z"
  }
}
  ```
---

## Swipe (`/swipe`)

- `GET /api/swipe/stack` - Get swipe stack
  **Query Parameters:**
    - `isLocal`: boolean
    - `filters`: FilterSet object

  **Response:**
  ```json
  {
    "data": ["SwipeProfile"],
    "message": "string"
  }
  ```

- `POST /api/swipe/pass` - Pass on profile
  ```json
  {
    "destUser": "string",
    "data": "object"
  }
  ```

- `POST /api/swipe/like` - Like profile
  ```json
  {
    "destUser": "string",
    "likeType": "like" | "super_like",
    "comment": "string"
  }
  ```
  **Response:**
  ```json
  {
    "isMatch": "boolean",
    "matchId": "string",
    "message": "string"
  }
  ```

---

## Likes (`/likes`)

- `GET /api/likes/received` - Get received likes
- `GET /api/likes/sent` - Get sent likes
  **Response for both:**
  ```json
  {
    "data": [
      {
        "id": "string",
        "user": "PublicProfile",
        "likeType": "like" | "super_like",
        "comment": "string",
        "createdAt": "string"
      }
    ]
  }
  ```

- `POST /api/likes` - Send like
  ```json
  {
    "toUserId": "string",
    "likeType": "like" | "super_like",
    "message": "string"
  }
  ```

---

## Matches (`/matches`)

- `GET /api/matches` - Get all matches
  **Query Parameters:**
    - `page`: number (default: 1)
    - `limit`: number (default: 20)

  **Response:**
  ```json
  {
    "matches": [
      {
        "id": "string",
        "user": "MatchProfile",
        "matchedAt": "string",
        "lastMessage": "Message"
      }
    ],
    "totalCount": "number",
    "hasMore": "boolean"
  }
  ```

- `DELETE /api/matches/:matchId` - Unmatch user

---

## Filters (`/filters`)

- `GET /api/filters` - Get swipe/match filters
- `PUT /api/filters` - Update filters
  ```json
  {
    "ageRange": {
      "min": "number",
      "max": "number"
    },
    "locationFilter": {
      "isLocal": "boolean",
      "maxDistance": "number"
    },
    "preferences": {
      "gender": ["string"],
      "ethnicity": ["string"],
      "religion": ["string"],
      "relationshipType": ["string"]
    }
  }
  ```

---

## Chats (`/chats`)

- `GET /api/chats` - List all chats
  **Response:**
  ```json
  [
    {
      "_id": "string",
      "participants": ["Participant"],
      "lastMessage": {
        "_id": "string",
        "text": "string",
        "createdAt": "string",
        "sender": "string"
      },
      "unreadCount": "number",
      "pinned": "boolean",
      "muted": "boolean",
      "updatedAt": "string"
    }
  ]
  ```

- `POST /api/chats/open` - Open/create chat
  ```json
  {
    "userId": "string"
  }
  ```

- `GET /api/chats/:chatId/messages` - Get messages
  **Query Parameters:**
    - `page`: number
    - `limit`: number (default: 50)
    - `before`: messageId

  **Response:**
  ```json
  {
    "data": {
      "participants": ["Participant"],
      "messages": ["Message"],
      "hasMore": "boolean",
      "totalCount": "number"
    }
  }
  ```

- `POST /api/chats/:chatId/messages` - Send message
  ```json
  {
    "text": "string",
    "type": "text" | "image" | "voice",
    "imageUrl": "string",
    "voiceUrl": "string",
    "duration": "number"
  }
  ```

- `PATCH /api/chats/:chatId/read` - Mark as read
  ```json
  {
    "messageIds": ["string"]
  }
  ```

- `POST /api/chats/:chatId/pin` - Pin/unpin chat
  ```json
  {
    "isPinned": "boolean"
  }
  ```

- `POST /api/chats/:chatId/mute` - Mute/unmute chat
  ```json
  {
    "isMuted": "boolean"
  }
  ```

- `DELETE /api/chats/:chatId` - Delete chat

---

## Posts (`/posts`)

- `GET /api/posts` - List posts
  **Query Parameters:**
    - `userId`: string
    - `page`: number
    - `limit`: number

  **Response:**
  ```json
  {
    "posts": ["Post"],
    "totalCount": "number",
    "hasMore": "boolean"
  }
  ```

- `GET /api/posts/:postId` - Get single post
  **Response:** `Post`
  ```json
  {
    "id": "string",
    "media": {
      "type": "photo" | "video",
      "url": "string",
      "thumbnailUrl": "string",
      "duration": "number"
    },
    "caption": "string",
    "createdAt": "string",
    "updatedAt": "string"
  }
  ```

- `POST /api/posts` - Create post
  ```json
  {
    "media": {
      "type": "photo" | "video",
      "url": "string"
    },
    "caption": "string"
  }
  ```

- `PATCH /api/posts/:postId` - Update caption
  ```json
  {
    "caption": "string"
  }
  ```

- `DELETE /api/posts/:postId` - Delete post

---

## Upload (`/upload`)

- `POST /api/upload/presigned-url` - Get upload URL
  ```json
  {
    "fileName": "string",
    "fileType": "photo" | "audio" | "video",
    "contentType": "string"
  }
  ```
  **Response:**
  ```json
  {
    "uploadUrl": "string",
    "fileUrl": "string"
  }
  ```

- `POST /api/upload/complete` - Complete upload
  ```json
  {
    "url": "string",
    "key": "string",
    "fileType": "photo" | "audio" | "video",
    "description": "string",
    "order": "number"
  }
  ```

---

## Response Formats

### Success Responses
- **200 OK:** Request succeeded with data
- **201 Created:** Resource created successfully
- **204 No Content:** Success with no response body

### Error Response
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message",
    "details": {}
  }
}
```

### Pagination Format
```json
{
  "data": [],
  "totalCount": "number",
  "hasMore": "boolean",
  "page": "number",
  "limit": "number"
}
```
