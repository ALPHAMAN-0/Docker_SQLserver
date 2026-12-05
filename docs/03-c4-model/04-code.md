# C4 Level 4: Code, the Products table

The repository has no application code. Its only data definition is the `Products` table
that `scripts/02_storeDb.sql` creates in the `storeDb` database. The `section_b` database
has no tables yet, so this page shows only `Products`. It is for developers.

```mermaid
classDiagram
    class Products {
        +int Id
        +nvarchar Name
        +nvarchar Category
        +decimal Price
        +int Stock
        +datetime2 AddedAt
    }
```

## Elements

| Column | SQL type | Rules |
|--------|----------|-------|
| Id | `INT IDENTITY(1,1)` | Primary key |
| Name | `NVARCHAR(100)` | Not null |
| Category | `NVARCHAR(50)` | Not null |
| Price | `DECIMAL(10,2)` | Not null, `CHECK (Price >= 0)` |
| Stock | `INT` | Not null, `CHECK (Stock >= 0)` |
| AddedAt | `DATETIME2(0)` | Not null, default `SYSDATETIME()` |

## Relationships

None. The table has no foreign keys.

**Evidence:** `scripts/02_storeDb.sql`, `scripts/01_section_b.sql`
