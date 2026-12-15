Q6 — Design the core database tables for StaySphere.

We need to support:
- Multiple hotels.
- Multiple room types per hotel.
- Multiple physical rooms per room type.
- Daily inventory per room type.
- Customers booking multiple rooms for multiple nights.
- Booking cancellation and inventory release.
What tables would you create, and what would be the primary and foreign keys?

Start with your proposed table names and relationships. Don't write SQL yet. I'll review your data model before we implement it.

A - Hotels table (hotelid, name, location)
Room types table (roomtypeid,typename, hotelid, price)
physical rooms table (id, room no, roomtypeid, hotelid, status)
daily inventory table (datewise, roomtypeid,hotelid, availability, count, status)
Bookings table (id, inventoryid, roomtypeid,hotelid, status)
Customer table (id, name, details, bookingid)

3. Proposed normalized data model
Here is the structure I recommend:
HOTELS

hotel_id (PK)

name, location

ROOM_TYPES

room_type_id (PK)

hotel_id (FK)

name, base_price


PHYSICAL_ROOMS

room_id (PK)

hotel_id (FK)

room_type_id (FK)

room_number, status



DAILY_INVENTORY

inventory_id (PK)

hotel_id (FK)

room_type_id (FK)

stay_date

total_sellable, reserved, version

Unique constraint: hotel_id + room_type_id + stay_date

CUSTOMERS

customer_id (PK)

name, email, details

BOOKINGS

booking_id (PK)

customer_id (FK)

hotel_id (FK)

check_in, check_out

status, total_amount

BOOKING_ITEMS

booking_item_id (PK)

booking_id (FK)

room_type_id (FK)

quantity, price


ROOM_ASSIGNMENTS

assignment_id (PK)

booking_item_id (FK)

room_id (FK)

assigned_from, assigned_until




We also need a BOOKING_INVENTORY table to record exactly which dates and quantities each booking has reserved. This supports cancellation, modifications and inventory release reliably.
4. Principal Engineer considerations
Three constraints are especially important:
1. UNIQUE(hotel_id, room_type_id, stay_date) on daily inventory.
2. UNIQUE(hotel_id, room_number) on physical rooms.
3. CHECK(reserved >= 0 AND reserved <= total_sellable) on inventory.
Also, use CHECK(check_out > check_in) for bookings.

One important design detail: hotel ownership and room-type ownership should be enforced consistently, so a physical room cannot accidentally reference a room type belonging to another hotel.