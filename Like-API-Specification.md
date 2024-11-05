| 기능             | 메서드 | URI                    | 비고 |
| :--------------- | :----: | :--------------------- | :--: |
| 피드 좋아요 조회 |  GET   | /v2/feeds/{feed_id}/likes |  ❌  |
| 피드 좋아요      |  PUT  | /v2/feeds/{feed_id}/likes |  ❌  |
| 피드 좋아요 취소 | DELETE | /v2/feeds/{feed_id}/likes |  ❌  |

### 1️⃣ 피드 좋아요 조회

```typescript
interface Request {
  uri: '/v2/feeds/{feed_id}/likes';
  method: 'GET';
  body: {};
}

interface Response {
  code: '2000';
  data: {
    like: {
      totalCount: number;
      isLiked: boolean;
    };
  };
}
```

### 2️⃣ 피드 좋아요

```typescript
interface Request {
  uri: '/v2/feeds/{feed_id}/likes';
  method: 'PUT';
  body: {};
}

interface Response {
  code: '2000';
  data: {
    isLiked: boolean;
  };
}
```

### 3️⃣ 피드 좋아요 취소

```typescript
interface Request {
  uri: '/v2/feeds/{feed_id}/likes';
  method: 'DELETE';
  body: {};
}

interface Response {
  code: '2000';
  body: {
    isLiked: boolean;
  };
}
```
