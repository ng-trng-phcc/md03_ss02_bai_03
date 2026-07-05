# API Design — TaskManagement

## Entities

### User

| Field | Type | Mô tả |
|-------|------|-------|
| id | Integer | Khóa chính, tự động tăng |
| username | String | Tên đăng nhập |
| email | String | Địa chỉ email |
| role | String | Vai trò: `ADMIN` / `USER` |

### Task

| Field | Type | Mô tả |
|-------|------|-------|
| id | Integer | Khóa chính, tự động tăng |
| title | String | Tiêu đề công việc |
| description | String | Mô tả chi tiết |
| priority | String | Mức độ ưu tiên: `HIGH` / `MEDIUM` / `LOW` |
| assignedTo | Integer | ID của người dùng được gán (nullable) |

---

## Users

### GET /api/users — Lấy toàn bộ danh sách người dùng

```
Response 200 OK
[
  {
    "id": 1,
    "username": "user1",
    "email": "user1@gmail.com",
    "role": "ADMIN"
  },
  {
    "id": 2,
    "username": "user2",
    "email": "user2@gmail.com",
    "role": "USER"
  }
]
```

### POST /api/users — Tạo mới người dùng

```
Request Body
{
  "username": "user4",
  "email": "user4@gmail.com",
  "role": "USER"
}

Response 201 Created
{
  "id": 4,
  "username": "user4",
  "email": "user4@gmail.com",
  "role": "USER"
}
```

### PATCH /api/users/{id}/role — Cập nhật vai trò của người dùng

```
Request Body
{
  "role": "ADMIN"
}

Response 200 OK
{
  "id": 2,
  "username": "user2",
  "email": "user2@gmail.com",
  "role": "ADMIN"
}

Response 404 Not Found — Không tìm thấy user
```

### DELETE /api/users/{id} — Xóa người dùng khỏi hệ thống

```
Response 204 No Content

Response 404 Not Found — Không tìm thấy user
```

---

## Tasks

### GET /api/tasks — Lấy toàn bộ danh sách công việc

```
Response 200 OK
[
  {
    "id": 1,
    "title": "Fix login bug",
    "description": "Users cannot log in with valid credentials",
    "priority": "HIGH",
    "assignedTo": 1
  },
  {
    "id": 2,
    "title": "Add dark mode",
    "description": "Implement dark mode toggle in settings",
    "priority": "MEDIUM",
    "assignedTo": 2
  }
]
```

### POST /api/tasks — Tạo mới công việc

```
Request Body
{
  "title": "Deploy to production",
  "description": "Deploy the latest build to production server",
  "priority": "HIGH",
  "assignedTo": 1
}

Response 201 Created
{
  "id": 11,
  "title": "Deploy to production",
  "description": "Deploy the latest build to production server",
  "priority": "HIGH",
  "assignedTo": 1
}
```

### PATCH /api/tasks/{id}/status — Cập nhật trạng thái một công việc

Ghi chú: Entity Task hiện tại chưa có field `status`, cần bổ sung sau (ví dụ: `TODO` / `IN_PROGRESS` / `DONE`).

```
Request Body
{
  "status": "DONE"
}

Response 200 OK
{
  "id": 1,
  "title": "Fix login bug",
  "description": "Users cannot log in with valid credentials",
  "priority": "HIGH",
  "assignedTo": 1,
  "status": "DONE"
}

Response 404 Not Found — Không tìm thấy task
```

### DELETE /api/tasks/{id} — Xóa một công việc

```
Response 204 No Content

Response 404 Not Found — Không tìm thấy task
```

### GET /api/tasks?priority=high — Tìm các công việc có mức độ ưu tiên là "high"

```
Response 200 OK
[
  {
    "id": 1,
    "title": "Fix login bug",
    "description": "Users cannot log in with valid credentials",
    "priority": "HIGH",
    "assignedTo": 1
  },
  {
    "id": 4,
    "title": "Optimize database queries",
    "description": "Improve performance of slow queries",
    "priority": "HIGH",
    "assignedTo": 1
  }
]
```

### GET /api/tasks?priority=high&assignedTo=1 — Tìm công việc priority "high" và giao cho user id = 1

```
Response 200 OK
[
  {
    "id": 1,
    "title": "Fix login bug",
    "description": "Users cannot log in with valid credentials",
    "priority": "HIGH",
    "assignedTo": 1
  },
  {
    "id": 4,
    "title": "Optimize database queries",
    "description": "Improve performance of slow queries",
    "priority": "HIGH",
    "assignedTo": 1
  }
]
```

### GET /api/users/{id}/tasks — Liệt kê toàn bộ công việc của một người dùng

```
Response 200 OK
[
  {
    "id": 1,
    "title": "Fix login bug",
    "description": "Users cannot log in with valid credentials",
    "priority": "HIGH",
    "assignedTo": 1
  },
  {
    "id": 4,
    "title": "Optimize database queries",
    "description": "Improve performance of slow queries",
    "priority": "HIGH",
    "assignedTo": 1
  }
]

Response 404 Not Found — Không tìm thấy user
```

### PATCH /api/tasks/{id}/assign — Gắn công việc cho người dùng

```
Request Body
{
  "assignedTo": 3
}

Response 200 OK
{
  "id": 1,
  "title": "Fix login bug",
  "description": "Users cannot log in with valid credentials",
  "priority": "HIGH",
  "assignedTo": 3
}

Response 404 Not Found — Không tìm thấy task hoặc user
```

---

## Summary

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/api/users` | Lấy toàn bộ danh sách người dùng |
| POST | `/api/users` | Tạo mới người dùng |
| PATCH | `/api/users/{id}/role` | Cập nhật vai trò của người dùng |
| DELETE | `/api/users/{id}` | Xóa người dùng |
| GET | `/api/tasks` | Lấy toàn bộ danh sách công việc (có thể lọc theo query params) |
| POST | `/api/tasks` | Tạo mới công việc |
| PATCH | `/api/tasks/{id}/status` | Cập nhật trạng thái công việc |
| DELETE | `/api/tasks/{id}` | Xóa công việc |
| GET | `/api/users/{id}/tasks` | Liệt kê công việc của một người dùng |
| PATCH | `/api/tasks/{id}/assign` | Gắn công việc cho người dùng |
