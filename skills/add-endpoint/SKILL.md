---
name: add-endpoint
description: >-
  Adds a FastAPI endpoint through Router → Service → Repository → Schema for
  Hotel Booking. Enforces layered architecture, Depends() injection, and
  .cursorrules conventions. Use when adding an API route, new endpoint, or
  extending rooms/bookings/admin APIs.
---

# Add Endpoint

## Prompt gốc (user intent)

Thêm endpoint `[METHOD] [PATH]` vào hệ thống.
Tạo đầy đủ: Router → Service → Repository → Schema.
Đảm bảo: type hints, error handling, dependency injection đúng chuẩn `.cursorrules`.
Không viết business logic trong Router, không query DB trong Service.

## Workflow

1. **Xác định use case** — method, path, auth (public / JWT guest / admin), request/response JSON theo spec API Agent.
2. **Schema** (`schemas/{domain}_schema.py`) — Pydantic v2 Request + Response; tách khỏi ORM.
3. **Repository** (`repositories/{domain}_repository.py`) — chỉ SQLAlchemy queries; thêm method mới nếu cần.
4. **Service** (`services/{domain}_service.py`) — business logic, raise domain exceptions, docstring trên public methods.
5. **Router** (`routers/{domain}.py`) — gọi Service qua `Depends()`, map exception → `HTTPException`, wrap response:

```json
{ "success": true, "message": "...", "data": { } }
```

Lỗi: `"success": false`, `"error_code": "ROOM_NOT_AVAILABLE"` (hoặc mã tương ứng).

6. **Đăng ký router** — include trong `main.py` nếu file router mới.
7. **Dependency factories** — `get_{domain}_service`, `get_{domain}_repository` trong `dependencies/` hoặc module DI hiện có.

## Quy tắc bắt buộc

| Tầng | Được | Không được |
|------|------|------------|
| Router | Parse request, `Depends`, HTTP status | Business logic, `db.execute` |
| Service | Validate, orchestrate, transaction | Query DB trực tiếp |
| Repository | CRUD, `select`, `with_for_update` | Raise `HTTPException` |
| Schema | Pydantic models | Import ORM làm response |

- Endpoint path: `/kebab-case` khi nhiều từ.
- Booking / availability: transaction + `SELECT ... FOR UPDATE` trong Service (gọi qua Repository).
- Service raise `RoomNotAvailableException` v.v.; Router bắt và trả 409/400 với `error_code`.

## Router mẫu

```python
@router.post("/bookings", response_model=ApiResponse[BookingResponse])
async def create_booking(
    body: BookingCreate,
    booking_service: BookingService = Depends(get_booking_service),
    current_user: User = Depends(get_current_user),
) -> ApiResponse[BookingResponse]:
    booking = await booking_service.create_booking(
        user_id=current_user.id,
        room_id=body.room_id,
        check_in=body.check_in,
        check_out=body.check_out,
        payment_method=body.payment_method,
    )
    return ApiResponse.ok(data=BookingResponse.model_validate(booking))
```

## Checklist

- [ ] Đủ 4 tầng (hoặc mở rộng file hiện có, không bỏ tầng)
- [ ] Type hints trên mọi signature
- [ ] `Depends()` cho service và auth
- [ ] Response wrap `success` / `message` / `data`
- [ ] Không logic nghiệp vụ trong Router
- [ ] Không SQL trong Service
