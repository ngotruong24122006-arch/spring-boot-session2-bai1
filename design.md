# Task Management RESTful API Design

## Base URL
`/api`

## 1. User API

### GET /users
Lấy danh sách người dùng.

### POST /users
Tạo người dùng mới.

Request:
```json
{
  "name":"Nguyen Van A",
  "email":"a@gmail.com",
  "role":"USER"
}
```

Validation:
- name: không rỗng
- email: đúng định dạng
- role: ADMIN hoặc USER

### PATCH /users/{id}/role
```json
{"role":"ADMIN"}
```

### DELETE /users/{id}

### GET /users/{id}/tasks
Liệt kê công việc của người dùng.

---

## 2. Task API

### GET /tasks

### POST /tasks
```json
{
  "title":"Finish Spring Boot",
  "description":"Complete REST API",
  "priority":"HIGH",
  "status":"TODO",
  "userId":1
}
```

Validation:
- title không rỗng
- priority: LOW|MEDIUM|HIGH
- status: TODO|IN_PROGRESS|DONE
- userId phải tồn tại

### PATCH /tasks/{id}/status
```json
{"status":"DONE"}
```

### DELETE /tasks/{id}

### GET /tasks?priority=HIGH

### GET /tasks?priority=HIGH&userId=1

### PATCH /tasks/{taskId}/assign
```json
{"userId":1}
```

Logic:
- Kiểm tra userId tồn tại.
- Nếu có thì gán Task cho User.
- Nếu không có trả về 404.

## Quan hệ

User (1) ----< Task (N)

Khóa ngoại:
`task.user_id -> user.id`

## HTTP Methods

- GET: Lấy dữ liệu
- POST: Tạo mới
- PATCH: Cập nhật
- DELETE: Xóa

## Validation

### User
- name: NotBlank
- email: Email
- role: ADMIN hoặc USER

### Task
- title: NotBlank
- priority: LOW/MEDIUM/HIGH
- status: TODO/IN_PROGRESS/DONE
- userId phải tồn tại
