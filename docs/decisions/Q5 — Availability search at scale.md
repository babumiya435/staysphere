Q5 — Availability search at scale

Imagine StaySphere has:
- 10,000 hotels.
- 1 million customers.
- 50,000 concurrent users searching for hotel availability.
- PostgreSQL as the source of truth.
- Redis available for caching.
Every customer searches hotels by location, check-in date, checkout date, room type and number of guests.

How would you design the availability-search architecture so that PostgreSQL doesn't become overloaded, Redis doesn't return dangerously stale inventory, and actual bookings never oversell rooms?

Explain your approach before we discuss implementation.

A - i would use the redis cache for most frequest searches, i would use the actual postgre data while opening individual hetel for booking to avoid the stale data on the availability, i would also updtae the redis cache with some timeframe to get the recent data from postgre, to avoid oversell will get the actual consistant data from postgre instead of redis cache - simultaniously update the redis with the consistance data for future searches

4. A subtle Principal Engineer consideration
Your statement about simultaneously updating Redis after PostgreSQL is correct in intent, but there is a race condition:
- Booking A updates PostgreSQL.
- Booking A's cache update is delayed.
- Booking B updates PostgreSQL and Redis.
- Booking A's delayed cache update arrives afterward.
Redis could now contain older availability.

Use versioned inventory updates or invalidation rather than blindly overwriting cached values. A transactional outbox can reliably publish the database change, and consumers can reject older versions.