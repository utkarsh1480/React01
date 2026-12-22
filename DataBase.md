# Referential Integrity and Delete Operations

## 1. Referential Integrity

Referential Integrity is a database rule that ensures relationships between tables remain valid and consistent.

### Practical Example: E-commerce Website

**Users Table (Parent)**

| id | name |
|---|---|
| 1 | Utkarsh |
| 2 | Rahul |

**Orders Table (Child)**

| orderId | product | userId |
|---|---|---|
| 101 | Laptop | 1 |
| 102 | Mobile | 2 |

Here, `userId` represents the user who placed the order.

### Scenario 1: Creating an Order

Suppose the backend receives the following data:

```javascript
{
    product: "MacBook",
    userId: 5
}
```

But user 5 does not exist in the Users table.

How can a user who does not exist place an order?

The database must reject this operation. This rule is called Referential Integrity.

### How does the database enforce this rule?

Using a foreign key constraint.

```sql
FOREIGN KEY (userId) REFERENCES Users(id)
```

Now the database automatically validates the userId before inserting an order.

### Scenario 2: Deleting a User

Suppose Utkarsh has three orders, and we delete Utkarsh from the Users table.

His orders would still reference a user who no longer exists. These are called orphan records.

To prevent this situation, the database provides referential actions such as CASCADE, RESTRICT and SET NULL.

## 2. Cascade Delete

When a parent record is deleted, all associated child records are automatically deleted.

```sql
FOREIGN KEY (userId)
REFERENCES Users(id)
ON DELETE CASCADE
```

Example: Deleting Utkarsh automatically deletes his orders.

## 3. Restrict Delete

Prevents deletion of a parent record if associated child records exist.

```sql
FOREIGN KEY (userId)
REFERENCES Users(id)
ON DELETE RESTRICT
```

Example: Utkarsh cannot be deleted because his orders still exist.

## 4. Other Referential Actions

| Action | Behaviour |
|---|---|
| CASCADE | Deletes associated child records |
| RESTRICT | Prevents parent deletion |
| SET NULL | Sets foreign key to NULL |
| SET DEFAULT | Sets foreign key to its default value |
| NO ACTION | Rejects constraint violations |

## 5. Hard Delete

Physically removes a record from the database.

```sql
DELETE FROM Users WHERE id = 1;
```

## 6. Soft Delete

Marks a record as deleted without physically removing it.

```sql
UPDATE Users
SET deletedAt = CURRENT_TIMESTAMP
WHERE id = 1;
```

Fetch active users:

```sql
SELECT * FROM Users
WHERE deletedAt IS NULL;
```

**Advantages:**
- Data recovery
- Maintains history
- Prevents accidental permanent deletion

**Disadvantages:**
- Additional storage
- Additional filtering in queries

## 7. Orphan Records

A child record whose referenced parent record does not exist is called an orphan record.

Referential Integrity prevents orphan records.

## 8. Relationship Between Foreign Key, Referential Integrity and Cascade

```sql
CREATE TABLE Orders (
    id INT PRIMARY KEY,
    userId INT,
    FOREIGN KEY (userId)
    REFERENCES Users(id)
    ON DELETE CASCADE
);
```

- **Referential Integrity:** What rule must be maintained?
- **Foreign Key:** How is the rule enforced?
- **Cascade Delete:** What happens when the parent is deleted?

Both Referential Integrity enforcement and Cascade Delete work through foreign key constraints.

## 9. Interview Key Points

- Referential Integrity maintains valid relationships between tables.
- Foreign keys enforce Referential Integrity.
- Referential Integrity applies to insert, update and delete operations.
- Cascade Delete is one way to maintain Referential Integrity during deletion.
- Cascade and Restrict are configured on foreign keys.
- Soft Delete does not automatically trigger Cascade Delete.
- Hard Delete physically removes data, while Soft Delete logically removes data.

## Quick Revision

| Concept | Purpose |
|---|---|
| Referential Integrity | Database rule |
| Foreign Key | Mechanism to enforce the rule |
| Cascade Delete | Delete dependent records |
| Restrict Delete | Block parent deletion |
| Hard Delete | Physical deletion |
| Soft Delete | Logical deletion |
