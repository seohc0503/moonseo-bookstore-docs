# V7__users_phone_nullable.sql

```sql
-- =========================================================
-- Flyway V7: users.phone nullable for social signup / optional profile contact
-- =========================================================

ALTER TABLE users MODIFY COLUMN phone VARCHAR(20) NULL;
```