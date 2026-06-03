---
name: write-test
description: >-
  Viết pytest unit test cho Service methods trong Hotel Booking (happy path,
  ROOM_NOT_AVAILABLE, invalid data). Dùng pytest-asyncio và AsyncMock cho
  Repository. Use when the user asks to write tests, add test coverage, or
  test a Service method.
---

# Write Service Tests

## Yêu cầu cốt lõi

Viết pytest test cho Service method sau. Bao gồm:
- Happy path
- Test case phòng đã bị đặt (ROOM_NOT_AVAILABLE)
- Test case dữ liệu invalid
Dùng pytest-asyncio, mock Repository bằng AsyncMock.

User sẽ dán Service method vào request. Đọc method đó trước khi viết test.

## Workflow

1. **Đọc Service method** — xác định dependencies (repositories, db session), exceptions được raise, và return type.
2. **Tìm hoặc tạo file test** — `tests/services/test_{service_name}.py` (mirror cấu trúc `services/`).
3. **Mock tầng Repository** — không gọi DB thật; mock mọi repo method mà Service gọi.
4. **Viết 3 nhóm test** (tối thiểu):
   - Happy path: mock repo trả về data hợp lệ → assert kết quả đúng, repo được gọi đúng args.
   - ROOM_NOT_AVAILABLE: mock `check_availability` / `check_conflict` trả conflict → assert raise `RoomNotAvailableException` (hoặc exception tương ứng).
   - Invalid data: dates sai thứ tự, field thiếu, amount không khớp → assert raise validation/domain exception **trước khi** gọi repo (nếu Service validate trước).
5. **Chạy test** — `pytest tests/services/test_{service_name}.py -v` và sửa đến khi pass.

## Quy tắc mock

- Dùng `AsyncMock` cho mọi async repo method.
- Inject mock qua constructor Service (giống DI thật), không patch global.
- Mock `db.begin()` nếu Service dùng transaction:

```python
mock_db = AsyncMock()
mock_db.begin.return_value.__aenter__ = AsyncMock(return_value=None)
mock_db.begin.return_value.__aexit__ = AsyncMock(return_value=None)
```

- Assert repo được gọi: `mock_repo.create.assert_awaited_once_with(...)`.
- Assert repo **không** được gọi khi validation fail: `mock_repo.create.assert_not_awaited()`.

## Cấu trúc file test

```python
import pytest
from unittest.mock import AsyncMock
from datetime import date

from services.booking_service import BookingService
from exceptions.booking_exceptions import RoomNotAvailableException


@pytest.fixture
def mock_booking_repo() -> AsyncMock:
    return AsyncMock()


@pytest.fixture
def mock_room_repo() -> AsyncMock:
    return AsyncMock()


@pytest.fixture
def booking_service(mock_booking_repo, mock_room_repo) -> BookingService:
    mock_db = AsyncMock()
    mock_db.begin.return_value.__aenter__ = AsyncMock(return_value=None)
    mock_db.begin.return_value.__aexit__ = AsyncMock(return_value=None)
    return BookingService(
        db=mock_db,
        booking_repo=mock_booking_repo,
        room_repo=mock_room_repo,
    )


@pytest.mark.asyncio
async def test_create_booking_success(booking_service, mock_booking_repo, mock_room_repo):
    ...


@pytest.mark.asyncio
async def test_create_booking_room_not_available(booking_service, mock_booking_repo):
    ...


@pytest.mark.asyncio
async def test_create_booking_invalid_dates(booking_service, mock_booking_repo):
    ...
```

## Checklist trước khi hoàn thành

- [ ] Chỉ test Service layer — không test Router, không hit DB
- [ ] Có `@pytest.mark.asyncio` trên mọi async test
- [ ] Mock đúng tên method mà Service thực sự gọi (đọc code, không đoán)
- [ ] Exception test dùng `pytest.raises(ExpectedException)`
- [ ] Happy path assert cả return value và side effects (repo calls)
- [ ] Test chạy pass với `pytest -v`

## Ví dụ đầy đủ

Xem [examples.md](examples.md) cho test mẫu `BookingService.create_booking()`.
