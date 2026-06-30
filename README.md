## Phần 1. Chỉ ra lỗi bằng test case

| STT | Dữ liệu gửi lên                        | Kết quả hiện tại                 | Kết quả đúng mong muốn                                                        | Lỗi phát hiện                                         |
| --- | -------------------------------------- | -------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------- |
| 1   | `{"student_id":"SV001","course_id":1}` | API vẫn tạo thêm bản ghi đăng ký | Trả về lỗi **400 Bad Request**: "Student has already enrolled in this course" | Không kiểm tra đăng ký trùng                          |
| 2   | `{"student_id":"SV002","course_id":1}` | API vẫn tạo thêm bản ghi đăng ký | Trả về lỗi **400 Bad Request**: "Student has already enrolled in this course" | Cho phép học viên đăng ký cùng một khóa học nhiều lần |

---

# Phần 2. Source code sau khi sửa

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel

app = FastAPI()

enrollments = [
    {
        "id": 1,
        "student_id": "SV001",
        "course_id": 1
    },
    {
        "id": 2,
        "student_id": "SV002",
        "course_id": 1
    }
]


class EnrollmentCreate(BaseModel):
    student_id: str
    course_id: int


@app.post("/enrollments", status_code=status.HTTP_201_CREATED)
def create_enrollment(enrollment: EnrollmentCreate):
    # Kiểm tra học viên đã đăng ký khóa học hay chưa
    for item in enrollments:
        if (
            item["student_id"] == enrollment.student_id
            and item["course_id"] == enrollment.course_id
        ):
            raise HTTPException(
                status_code=status.HTTP_400_BAD_REQUEST,
                detail="Student has already enrolled in this course"
            )

    new_enrollment = {
        "id": len(enrollments) + 1,
        "student_id": enrollment.student_id,
        "course_id": enrollment.course_id
    }

    enrollments.append(new_enrollment)

    return {
        "message": "Enroll successfully",
        "data": new_enrollment
    }
```

---

## Kết quả sau khi sửa

### Test 1 (Đăng ký trùng)

**Request**

```json
POST /enrollments

{
    "student_id": "SV001",
    "course_id": 1
}
```

**Response**

```json
Status Code: 400 Bad Request

{
    "detail": "Student has already enrolled in this course"
}
```

---

### Test 2 (Đăng ký mới)

**Request**

```json
POST /enrollments

{
    "student_id": "SV001",
    "course_id": 2
}
```

**Response**

```json
Status Code: 201 Created

{
    "message": "Enroll successfully",
    "data": {
        "id": 3,
        "student_id": "SV001",
        "course_id": 2
    }
}
```

### Đáp ứng yêu cầu
