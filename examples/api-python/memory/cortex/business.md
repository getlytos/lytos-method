# Memory — Business Context

---

### A book can be in several collections

**Rule**: Many-to-many relationship between Book and Collection.
**Why**: The same book can be "Science fiction" AND "To read this summer".
**Code impact**: `book_collection` association table in the database.

### A reading is linked to a single book

**Rule**: One-to-many relationship. A book can have several readings (re-reads).
**Why**: You can re-read a book and have different notes each time.
**Code impact**: `book_id` as a foreign key in the `reading` table.

### The rating is optional

**Rule**: A reading can exist without a rating (0-5 stars). The rating is added after reading.
**Why**: The user can mark a book as "in progress" before rating it.
**Code impact**: `rating` is nullable in the model and the schema.
