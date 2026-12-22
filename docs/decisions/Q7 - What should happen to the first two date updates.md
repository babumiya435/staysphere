Now imagine a customer books:
- 2 Deluxe rooms.
- December 15, 16 and 17.
- The inventory is 2, 2 and 1 respectively.
The customer needs two rooms on all three nights.

Your transaction successfully updates December 15 and December 16, but December 17 has only one room available.

Q5.2 — What should happen to the first two date updates?

Explain:
1. Whether you keep or roll back those updates.
2. How PostgreSQL guarantees consistency.
3. What response the customer should receive.
This tests whether you understand multi-row transactional atomicity, not just single-row locking.

A - will roll back those updates if any of the update fails to make sure the inventary is intacted
Update transaction will take care of those datetyped consistance transactions and only then will commit the data to the postgre other wise reject the update and booking
customer should receive the un availability of the respective dated booking

Your expected behavior:
1. Begin transaction.
2. Update December 15 inventory.
3. Update December 16 inventory.
4. December 17 update fails.
5. Roll back the entire transaction.
6. All three dates retain their original inventory.
7. Return an availability error to the customer.
2. Why this works
PostgreSQL provides ACID transaction guarantees.
- Atomicity: Either all three date updates succeed or none do.
- Consistency: Database constraints and business rules remain valid.
- Isolation: Concurrent transactions cannot incorrectly consume the same inventory.
- Durability: Once committed, the reservation updates persist.

{
  "code": "INSUFFICIENT_INVENTORY",
  "message": "Requested room inventory is unavailable.",
  "unavailableDates": [
    "2026-12-17"
  ]
}