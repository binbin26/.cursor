---
name: gen-pydantic
description: >-
  Generates Pydantic v2 Create, Update, and Response schemas from a SQLAlchemy
  model for Hotel Booking. Use when creating schemas, request/response DTOs,
  or converting ORM models to Pydantic.
---

# Generate Pydantic Schemas

## Prompt gốc (user intent)

Từ SQLAlchemy model sau, sinh ra:
- `[Model]Create` (input khi tạo mới)
- `[Model]Update` (input khi cập nhật, mọi field `Optional`)
- `[Model]Response` (output trả về, bao gồm `id` và timestamps)

Dùng Pydantic v2, thêm `Field` validators phù hợp.

User dán ORM model — đọc columns, FK, ENUM, `nullable` trước khi sinh.

## Quy tắc mapping

| ORM | Create | Update | Response |
|-----|--------|--------|----------|
| `id`, `created_at` | Không | Không | Có |
| `password_hash` | Không (dùng schema auth riêng) | Không | Không |
| FK required | Có | `Optional` | Có (id hoặc nested tùy API) |
| Có default DB | Optional hoặc bỏ | `Optional` | Giá trị thực tế |
| `DECIMAL` | `Decimal` | `Optional[Decimal]` | `Decimal` |
| `DATE` / `DATETIME` | `date` / `datetime` | `Optional[...]` | Cùng kiểu |
| ENUM SQLAlchemy | `Literal` hoặc `StrEnum` | `Optional[...]` | Cùng enum |

- File: `schemas/{snake}_schema.py`, class `PascalCase`.
- `model_config = ConfigDict(from_attributes=True)` trên **Response** để `model_validate(orm_instance)`.
- Create/Update: **không** import ORM; chỉ mirror field names (`snake_case`).

## Template (Pydantic v2)

```python
from datetime import date, datetime
from decimal import Decimal
from typing import Optional

from pydantic import BaseModel, ConfigDict, Field, field_validator


class BookingCreate(BaseModel):
    room_id: int = Field(..., gt=0)
    check_in: date
    check_out: date
    payment_method: str = Field(..., min_length=1, max_length=50)

    @field_validator("check_out")
    @classmethod
    def check_out_after_check_in(cls, v: date, info) -> date:
        check_in = info.data.get("check_in")
        if check_in is not None and v <= check_in:
            raise ValueError("check_out must be after check_in")
        return v


class BookingUpdate(BaseModel):
    check_in: Optional[date] = None
    check_out: Optional[date] = None
    payment_method: Optional[str] = Field(None, max_length=50)


class BookingResponse(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    user_id: int
    room_id: int
    check_in: date
    check_out: date
    total_nights: int
    total_price: Decimal
    status: str
    payment_method: Optional[str] = None
    created_at: datetime
```

## Validators thường dùng (Hotel Booking)

- Dates: `check_out > check_in`; không đặt quá khứ (nếu product yêu cầu).
- Money: `Field(gt=0)`; payment `amount` khớp `total_price` ở schema payment riêng.
- Email / phone: `EmailStr`, regex phone nếu có trong project.
- Enum `status`: khớp `database.sql` (`pending`, `confirmed`, `cancelled`, `completed`).

## Checklist

- [ ] Ba class: `Create`, `Update`, `Response`
- [ ] Pydantic v2 (`field_validator`, `ConfigDict`)
- [ ] Response có `from_attributes=True`
- [ ] Không lộ `password_hash` hoặc secret columns
- [ ] Tách file schema, không nhét vào `models/`
