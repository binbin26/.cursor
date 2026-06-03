---
name: fix-overbooking
description: >-
  Reviews booking/availability code for missing SELECT FOR UPDATE, missing
  transactions, and check-then-insert race conditions. Proposes concrete fixes.
  Use when reviewing overbooking, race conditions, concurrent bookings, or
  SELECT FOR UPDATE in booking flows.
---

# Fix Overbooking

## Prompt gốc (user intent)

Review đoạn code sau và kiểm tra:
1. Có `SELECT FOR UPDATE` khi check phòng trống chưa?
2. Có wrap trong transaction không?
3. Có thể xảy ra race condition giữa check và insert không?

Nếu có lỗi, đề xuất fix với code cụ thể.

User sẽ dán code vào request — đọc toàn bộ flow (Router → Service → Repository) trước khi kết luận.

## Review checklist

Đánh dấu từng mục **PASS** / **FAIL** / **N/A**:

- [ ] **Transaction:** `async with db.begin()` (hoặc tương đương) bọc *cả* lock, availability check, và insert/update.
- [ ] **Row lock:** `with_for_update()` (hoặc lock đúng bảng `rooms` / booking row) *trước* khi quyết định còn phòng.
- [ ] **Atomic check+write:** Không có `await check()` rồi `commit` rồi `await insert()` ở hai transaction riêng.
- [ ] **No early read:** Không `db.get(Room)` / `select` không lock rồi tin kết quả khi insert.
- [ ] **Repository boundary:** Lock và conflict query nằm Repository; Service orchestrate trong transaction.
- [ ] **Idempotent errors:** Conflict → `RoomNotAvailableException` / `ROOM_NOT_AVAILABLE`, không silent double book.

## Anti-patterns (FAIL)

```python
# SAI: check và insert tách transaction
available = await repo.check_conflict(...)  # auto-commit
await repo.create(...)  # request khác có thể chen giữa

# SAI: không lock
room = await db.get(Room, room_id)
if not await repo.has_conflict(...):
    await repo.create(...)

# SAI: lock sau khi đã check
if await repo.check_conflict(...):
    raise RoomNotAvailableException()
room = await repo.get_with_lock(room_id)  # quá muộn
```

## Pattern đúng (tham chiếu fix)

```python
async with self.db.begin():
    room = await self.room_repo.get_with_lock(room_id)
    if await self.booking_repo.check_conflict(room_id, check_in, check_out):
        raise RoomNotAvailableException()
    return await self.booking_repo.create(...)
```

Repository:

```python
stmt = select(Room).where(Room.id == room_id).with_for_update()
result = await self.db.execute(stmt)
return result.scalar_one()
```

## Output format

1. **Verdict** — An toàn / Có rủi ro overbooking / Không đủ context
2. **Findings** — từng FAIL với dòng/file (nếu biết)
3. **Fix** — patch hoặc snippet thay thế, giữ layered architecture
4. **Verify** — gợi ý test: 2 concurrent `create_booking` cùng room/dates (pytest hoặc integration)

## Phạm vi

- Áp dụng cho `create_booking`, đổi dates, hoặc bất kỳ flow **check availability rồi ghi booking**.
- `search_available_rooms` (read-only) không cần `FOR UPDATE` nhưng không được dùng thay cho lock lúc tạo booking.
