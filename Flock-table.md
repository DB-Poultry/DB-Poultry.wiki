The Flock table has three columns:
1. `Flock_ID` (PK), it is set as a `SERIAL` type to allow for auto-incrementing the PK.
2. `Starting_Count`, it is an `INTEGER` with the constraint that it is not zero, negative, or null. This defines the total number of chickens in the Flock at the start. This value is not updated and does not change for the entire lifetime of the column.
3. `Starting_Date`, is a unique `DATE` that is also not null. This defines the date when the Flock was received by DB Poultry. The `Starting_Date` is unique since **there is only one Flock in the farm at a time**.

```sql
CREATE TABLE
    Flock (
        Flock_ID SERIAL PRIMARY KEY,
        Starting_Count INTEGER CHECK (Starting_Count > 0) NOT NULL,
        Starting_Date DATE UNIQUE NOT NULL
    );
```