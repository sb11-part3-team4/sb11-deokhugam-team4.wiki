

### 사용자 관리

| Method | URI | 설명 |
|--------|-----|------|
| `POST` | `/api/users` | 회원가입 |
| `POST` | `/api/users/login` | 로그인 |
| `GET` | `/api/users/{userId}` | 사용자 정보 조회 |
| `PATCH` | `/api/users/{userId}` | 닉네임 수정 |
| `DELETE` | `/api/users/{userId}` | 사용자 논리 삭제 |
| `DELETE` | `/api/users/{userId}/hard` | 사용자 물리 삭제 |
| `GET` | `/api/users/power` | 기간별 파워 유저 목록 조회 |

### 도서 관리

| Method | URI | 설명 |
|--------|-----|------|
| `POST` | `/api/books` | 도서 등록 (썸네일 이미지 포함) |
| `GET` | `/api/books` | 도서 목록 조회 (키워드 검색 + 커서 페이지네이션) |
| `GET` | `/api/books/{bookId}` | 도서 상세 조회 |
| `PATCH` | `/api/books/{bookId}` | 도서 정보 수정 |
| `DELETE` | `/api/books/{bookId}` | 도서 논리 삭제 |
| `DELETE` | `/api/books/{bookId}/hard` | 도서 물리 삭제 |
| `GET` | `/api/books/popular` | 기간별 인기 도서 목록 조회 |
| `GET` | `/api/books/info` | ISBN으로 도서 정보 조회 (Naver API) |
| `POST` | `/api/books/isbn/ocr` | 도서 이미지 OCR → ISBN 인식 |

### 리뷰 관리

| Method | URI | 설명 |
|--------|-----|------|
| `POST` | `/api/reviews` | 리뷰 등록 |
| `GET` | `/api/reviews` | 리뷰 목록 조회 (키워드 검색 + 커서 페이지네이션) |
| `GET` | `/api/reviews/{reviewId}` | 리뷰 상세 조회 |
| `PATCH` | `/api/reviews/{reviewId}` | 리뷰 수정 |
| `DELETE` | `/api/reviews/{reviewId}` | 리뷰 논리 삭제 |
| `DELETE` | `/api/reviews/{reviewId}/hard` | 리뷰 물리 삭제 |
| `POST` | `/api/reviews/{reviewId}/like` | 리뷰 좋아요 / 취소 (토글) |
| `GET` | `/api/reviews/popular` | 기간별 인기 리뷰 목록 조회 |

### 댓글 관리

| Method | URI | 설명 |
|--------|-----|------|
| `POST` | `/api/comments` | 댓글 등록 |
| `GET` | `/api/comments` | 댓글 목록 조회 (커서 페이지네이션) |
| `GET` | `/api/comments/{commentId}` | 댓글 상세 조회 |
| `PATCH` | `/api/comments/{commentId}` | 댓글 수정 |
| `DELETE` | `/api/comments/{commentId}` | 댓글 논리 삭제 |
| `DELETE` | `/api/comments/{commentId}/hard` | 댓글 물리 삭제 |

### 알림 관리

| Method | URI | 설명 |
|--------|-----|------|
| `GET` | `/api/notifications` | 알림 목록 조회 (커서 페이지네이션) |
| `PATCH` | `/api/notifications/{notificationId}` | 알림 읽음 처리 |
| `PATCH` | `/api/notifications/read-all` | 모든 알림 일괄 읽음 처리 |
