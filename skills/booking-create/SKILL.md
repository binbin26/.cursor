---
name: booking-create
description: >-
  Implements the "create booking" use case across Router, Service, Repository,
  and Schema with transaction lock and ROOM_NOT_AVAILABLE. Use when creating
  POST /bookings, create_booking flow, or initial booking feature scaffolding.
---

# Booking Create Use Case

## Prompt gốc (user intent)

Tạo đầy đủ 4 file cho use case "Tạo đơn đặt phòng":
1. `routers/bookings.py` – endpoint `POST /bookings`
2. `services/booking_service.py` – method `create_booking()` với `SELECT FOR UPDATE`
3. `repositories/booking_repository.py` – method `check_availability()` / `check_conflict()` và `create()`
4. `schemas/booking_schema.py` – `BookingCreate` và `BookingResponse`

**YÊU CẦU CHỐNG OVERBOOKING:** Dùng transaction lock khi check phòng trống.
Trả về lỗi `ROOM_NOT_AVAILABLE` nếu phòng đã bị đặt trong khoảng thời gian đó.

## Thứ tự triển khai

1. **Schema** — `BookingCreate`: `room_id`, `check_in`, `check_out`, `payment_method`; validators (dates, `check_out > check_in`). `BookingResponse`: id, totals, status, timestamps.
2. **Repository** — trong **một transaction** do Service mở:
   - `get_with_lock(room_id)` → `select(Room).where(...).with_for_update()`
   - `check_conflict(room_id, check_in, check_out)` → overlap query trên `bookings` (status không cancelled)
   - `create(...)` → INSERT booking
3. **Service** — `create_booking()`:

```python
async def create_booking(
    self,
    user_id: int,
    room_id: int,
    check_in: date,
    check_out: date,
    payment_method: str,
) -> Booking:
    """Tạo đơn đặt phòng; lock phòng và kiểm tra conflict trong cùng transaction."""
    if check_out <= check_in:
        raise InvalidDateRangeException()

    async with self.db.begin():
        room = await self.room_repo.get_with_lock(room_id)
        if await self.booking_repo.check_conflict(room_id, check_in, check_out):
            raise RoomNotAvailableException()
        total_nights = (check_out - check_in).days
        total_price = total_nights * room.price_per_night
        return await self.booking_repo.create(
            user_id=user_id,
            room_id=room_id,
            check_in=check_in,
            check_out=check_out,
            total_nights=total_nights,
            total_price=total_price,
            payment_method=payment_method,
        )
```

4. **Router** — `POST /bookings`, JWT required, body `BookingCreate`, gọi Service, map `RoomNotAvailableException` → 409 + `error_code: "ROOM_NOT_AVAILABLE"`.

## Conflict query (Repository)

Hai khoảng `[check_in, check_out)` overlap khi:

`existing.check_in < new.check_out AND existing.check_out > new.check_in`

Chỉ tính booking `pending` / `confirmed` (không `cancelled`).

## Response

```json
{
  "success": true,
  "message": "Booking created",
  "data": { "id": 1, "room_id": 10, "total_price": "1500000.00", ... }
}
```

## Checklist

- [ ] `async with self.db.begin()` bọc lock + check + insert
- [ ] `with_for_update()` trên room (hoặc row lock tương đương)
- [ ] Không check availability **ngoài** transaction rồi insert sau
- [ ] `ROOM_NOT_AVAILABLE` ở Router, không trong Service
- [ ] Docstring trên `create_booking`
- [ ] Function ≤ 30 dòng — tách helper nếu cần

## Liên quan

- Review lock: skill `fix-overbooking`
- Unit test Service: skill `write-test` + [examples](../write-test/examples.md)
