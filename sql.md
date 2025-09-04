---
recall: header
---

# SQL Create Table
with two columns

```sql
    CREATE TABLE users (name TEXT, login_count INTEGER)
```

# SQL Insert Into Table
with two columns
```sql
    CREATE TABLE users (name TEXT, login_count INTEGER)
```

```sql
    INSERT INTO users (name, login_count) VALUES ('Amir', 1)
```

# SQL Insert 'Ms. Fluff' age in cats table
```sql
CREATE TABLE cats (name TEXT, age INTEGER)
```

```sql
INSERT INTO cats (name, age) VALUES ('Ms. Fluff', 3)
```

# SQL Create a forgein_key 

```sql
CREATE TABLE people (id INTEGER PRIMARY KEY, name TEXT)
CREATE TABLE cats (owner_id INTEGER REFERNCES(people(id)), name TEXT)
```
"Is it OK for a row to have no value for this foreign key?"
"Is it OK for two rows to have the same value for this foreign key?"

# Uniqueness Constraints
create a table cats with name and owner_name and ensure ower's can't have two cats with the same name

```sql
CREATE TABLE cats (
    name TEXT,
    owner_name TEXT,
    UNIQUE( name, owner_name )
  )
```

# LEFT JOIN

include results from the table on the left

```sql
users LEFT JOIN discounts
```
