# Example: BookingService.create_booking

Giả sử Service method:

```python
async def create_booking(
    self,
    user_id: int,
    room_id: int,
    check_in: date,
    check_out: date,
    payment_method: str,
) -> Booking:
    if check_out <= check_in:
        raise InvalidDateRangeException()

    async with self.db.begin():
        room = await self.room_repo.get_with_lock(room_id)
        has_conflict = await self.booking_repo.check_conflict(
            room_id, check_in, check_out
        )
        if has_conflict:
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

Test file tương ứng:

```python
import pytest
from datetime import date
from decimal import Decimal
from unittest.mock import AsyncMock, MagicMock

from services.booking_service import BookingService
from exceptions.booking_exceptions import (
    InvalidDateRangeException,
    RoomNotAvailableException,
)


@pytest.fixture
def mock_db() -> AsyncMock:
    db = AsyncMock()
    db.begin.return_value.__aenter__ = AsyncMock(return_value=None)
    db.begin.return_value.__aexit__ = AsyncMock(return_value=None)
    return db


@pytest.fixture
def mock_booking_repo() -> AsyncMock:
    return AsyncMock()


@pytest.fixture
def mock_room_repo() -> AsyncMock:
    repo = AsyncMock()
    room = MagicMock()
    room.price_per_night = Decimal("500000")
    repo.get_with_lock.return_value = room
    return repo


@pytest.fixture
def service(mock_db, mock_booking_repo, mock_room_repo) -> BookingService:
    return BookingService(
        db=mock_db,
        booking_repo=mock_booking_repo,
        room_repo=mock_room_repo,
    )


@pytest.mark.asyncio
async def test_create_booking_success(service, mock_booking_repo, mock_room_repo):
    check_in = date(2026, 6, 1)
    check_out = date(2026, 6, 4)
    expected_booking = MagicMock()
    mock_booking_repo.check_conflict.return_value = False
    mock_booking_repo.create.return_value = expected_booking

    result = await service.create_booking(
        user_id=1,
        room_id=10,
        check_in=check_in,
        check_out=check_out,
        payment_method="CARD",
    )

    assert result is expected_booking
    mock_room_repo.get_with_lock.assert_awaited_once_with(10)
    mock_booking_repo.check_conflict.assert_awaited_once_with(10, check_in, check_out)
    mock_booking_repo.create.assert_awaited_once()


@pytest.mark.asyncio
async def test_create_booking_room_not_available(service, mock_booking_repo):
    mock_booking_repo.check_conflict.return_value = True

    with pytest.raises(RoomNotAvailableException):
        await service.create_booking(
            user_id=1,
            room_id=10,
            check_in=date(2026, 6, 1),
            check_out=date(2026, 6, 4),
            payment_method="CARD",
        )

    mock_booking_repo.create.assert_not_awaited()


@pytest.mark.asyncio
async def test_create_booking_invalid_dates(service, mock_booking_repo):
    with pytest.raises(InvalidDateRangeException):
        await service.create_booking(
            user_id=1,
            room_id=10,
            check_in=date(2026, 6, 5),
            check_out=date(2026, 6, 1),
            payment_method="CARD",
        )

    mock_booking_repo.check_conflict.assert_not_awaited()
    mock_booking_repo.create.assert_not_awaited()
```
