# Restaurant Database (SQL Server)

Relational database design and implementation for restaurant operations, built in Microsoft SQL Server. The project covers the full path from business domain analysis to a working database: entity-relationship model, relational model, table creation, sample data, and business transactions implemented through views, functions and stored procedures.

> Faculty project for the course *Databases* (Baze podataka), Information Technology School (ITS), Belgrade, 2024.

## Project documentation

The complete project is documented in **[Restoran.pdf](Restoran.pdf)** (in Serbian). It contains everything: the domain description, diagrams, the relational model, all SQL code and screenshots of the results.

| Chapter | Content |
|---------|---------|
| 1-2 | Summary and business domain description |
| 3 | Data model diagrams (PMOV): Services, Procurement and the integrated model |
| 5 | Translating the PMOV into a relational model |
| 6 | SQL statements for creating the database and tables |
| 7 | SQL statements for inserting sample data |
| 8 | Table contents (screenshots from SQL Server) |
| 9 | Business transactions: views, functions and stored procedures |

## Business domain

The restaurant operates in several cities and locations. The database is split into two subsystems.

### 1. Services (Usluga)
- **Cities and locations:** each city can have zero or more restaurant locations.
- **Employees:** work at a location, may have a supervisor, and can hold different positions over time (with start and end dates).
- **Tables and reservations:** each table has a capacity and a status (free, reserved, occupied); reservations are handled by employees.
- **Orders:** received by at most one employee, with price and quantity.

### 2. Procurement (Nabavka)
- **Suppliers, buyers and producers:** suppliers deliver products made by producers to the restaurant (the buyer).
- **Products:** every product is either food or drink, with barcode, name, quantity and expiry date.
- **Deliveries:** each delivery is linked to an order, a supplier and a buyer.
- **Invoices and payments:** suppliers issue invoices (total, amount without VAT, VAT, due date), and buyers make payments against them.

## Database model

The database is designed using an entity-relationship model (PMOV), translated into a relational model with primary and foreign keys. It has 18 tables.

| Subsystem | Tables |
|-----------|--------|
| Services | `Grad`, `LokacijaRestorana`, `Radnik`, `Pozicija`, `Angazovanje`, `Sto`, `Rezervacija`, `Narudzbina` |
| Procurement | `Dostavljac`, `Porucilac`, `Proizvodjac`, `Proizvod`, `Hrana`, `Pice`, `Preuzima`, `Dostava`, `Faktura`, `Isplata` |

## Business transactions

Each subsystem has one business transaction, implemented with a view, a function (to check the result) and a stored procedure.

| Subsystem | Business transaction | View | Function | Procedure |
|-----------|---------------------|------|----------|-----------|
| Services | Reserving a table: check that the table is free, update its status and record the reservation | `pSveRezervacije` | `kdfPrikazRezervacija` | `kdpRezervisiSto` |
| Procurement | Recording a new delivery with an automatically generated delivery ID | `pDostave` | `kdfPrikazDostava` | `kdpDodavanjeDostave` |

Both procedures run inside transactions and roll back all changes if an error occurs, so the data stays consistent. The function is called before and after the procedure to verify the change. For example, adding a delivery for a non-existing supplier violates the foreign key constraint, and the procedure rolls the change back and prints the error.

Example calls from the documentation:

```sql
-- reserve table 107
EXEC kdpRezervisiSto @SifraRezervacije = 6, @SifraStola = 107, @SifraRadnika = 2,
                     @ImeKlijenta = 'Anja Jovic', @Vreme = '21:00', @Datum = '2024-10-02';
SELECT * FROM kdfPrikazRezervacija('2024-10-02');

-- add a new delivery
EXEC kdpDodavanjeDostave @SifraDostavljaca = 2, @Id = 2, @SifraNarudzbine = 5;
SELECT * FROM kdfPrikazDostava(3);
```

## Technologies

- Microsoft SQL Server (T-SQL)
- SQL Server Management Studio
- Views, user-defined functions, stored procedures, transactions

## Author

Saša Stojković
