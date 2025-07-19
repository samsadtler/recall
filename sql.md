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

# SQL Update 'Ms. Fluff' age in cats table

```sql
CREATE TABLE cats (name TEXT, age INTEGER)
INSERT INTO cats (name, age) VALUES ('Ms. Fluff', 3)
```

# SQL Create a forgein_key 

```sql
CREATE TABLE people (id INTEGER PRIMARY KEY, name TEXT)
CREATE TABLE cats (owner_id INTEGER REFERNCES(people(id)), name TEXT)
``