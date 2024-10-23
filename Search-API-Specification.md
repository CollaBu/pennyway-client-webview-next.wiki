|    기능     | 메서드 | URI                           | 비고 |
| :---------: | :----: | :---------------------------- | :--: |
|  피드 검색  |  GET   | /v2/feeds?target=&page=&size= |  ❌  |
| 사용자 검색 |  GET   | /v2/users?target=&page=&size= |  ❌  |

### 1️⃣ 피드 검색

```typescript
interface Request {
  uri: '/v2/feeds?target=&page=&size=';
  method: 'GET';
  query: {
    target: string; // 검색 키워드
    page: string; // 페이지
    size: string; // 개수
  };
  body: {};
}

interface Response {
  code: '2000';
  data: {
    feed: {
      contents: Feed[];
      currentPageNumber: number; // 현재 페이지
      pageSize: number; // 페이지 크기
      numberOfElements: number; // 실제 데이터의 수
      hasNextPage: boolean; // 다음 존재하는지
    };
  };
}

interface Feed {
  id: number;

  user: {
    id: number;
    profileImage: string;
    username: string;
  };

  content: string;
  images: Image[];

  likeCount: number;
  commentCount: number;

  isLiked: boolean;
  isBookmarked: boolean;

  createdAt: string;
  updatedAt: string;
}
```

### 2️⃣ 사용자 검색

```typescript
interface Request {
  uri: '/v2/users?target=&page=&size=';
  method: 'GET';
  query: {
    target: string; // 검색 키워드 (2자 제한)
    page: string; // 페이지
    size;
    string; // 개수
  };
  body: {};
}

interface Response {
  code: '2000';
  data: {
    user: {
      contents: User[];
      currentPageNumber: number; // 현재 페이지
      pageSize: number; // 페이지 크기
      numberOfElements: number; // 실제 데이터의 수
      hasNextPage: boolean; // 다음 존재하는지
    };
  };
}

interface User {
  id: number;
  profileImage: string;
  username: string;
}
```
