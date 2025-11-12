# ⚙️ MongoDB — Introduction & Basics

MongoDB is a **NoSQL**, **document-oriented** database used to store data in **JSON-like (BSON)** format.  
It’s designed for **high performance**, **scalability**, and **flexibility** in handling large datasets.

---

## 🧩 In short:
MongoDB stores data in **collections** instead of tables and **documents** instead of rows.

---

## 🧱 SQL vs MongoDB Comparison Table

| 🧠 Concept | 🗃️ SQL Database | 🍃 MongoDB |
|-------------|----------------|------------|
| **Database Type** | Relational (RDBMS) | NoSQL (Document-based) |
| **Data Format** | Tables with Rows & Columns | Collections with Documents (JSON-like) |
| **Schema** | Fixed schema | Dynamic / Flexible schema |
| **Primary Key** | `PRIMARY KEY` | `_id` (auto-generated ObjectId) |
| **Join Operation** | `JOIN` | `$lookup` (Aggregation) |
| **Transactions** | Supported (ACID) | Supported (since v4.0) |
| **Scalability** | Vertical | Horizontal (Sharding) |
| **Query Language** | SQL | MongoDB Query Language (MQL) |

---

## 🧠 Example Document

```json
{
  "_id": "6724fcae1234ab56c78d9012",
  "name": "Nandha Perumal",
  "age": 24,
  "skills": ["Node.js", "React", "MongoDB"],
  "location": { "city": "Chennai", "country": "India" }
}
```
## 💡 Tip

MongoDB uses BSON (Binary JSON) internally, which supports additional data types such as
Date, ObjectId, and Decimal128 that regular JSON doesn’t.