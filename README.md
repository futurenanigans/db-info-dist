# db-info

A read-only SQL Server catalog inspector for coding agents. This repository holds release archives of the db-info Claude Code plugin; install it from the [toolchest](https://github.com/futurenanigans/toolchest) marketplace:

```
/plugin marketplace add futurenanigans/toolchest
/plugin install db-info@toolchest
```

Then run `/db-info:setup`. It checks for .NET, tells you the exact command or `secrets.json` edit that registers a connection string without the credential passing through the conversation, and verifies the connection.

Alpha builds. The plugin carries the tool as one `bin/db-info.dll` and runs it with `dotnet`, so no native executable exists for Defender to quarantine; the first run of each release unpacks the tool into the per-user data folder. The prerequisite is the .NET 10 runtime on PATH, plus the SDK if you register connection strings with `dotnet user-secrets`. Nothing is installed globally.

Every command runs in a transaction that is rolled back, with `ApplicationIntent=ReadOnly` on the connection. Connection strings come only from user-secrets under id `db-info`, one `ConnectionStrings:<name>` key per database, so none passes through the command line.

## Commands

Claude runs each command as `dotnet <plugin>/bin/db-info.dll <command> [args] [options]`, written `db-info` below. The `db-info` skill in the plugin tells it when to use which. The output shown is real, from a small sample shop database with four tables, a view, a function and two procedures, read through a login that holds `db_datareader` and `VIEW DEFINITION`.

Names are one- or two-part; an unqualified name resolves through the login's default schema. Patterns use `%` as the only wildcard.

### `dbs`

The configured database names that `--db` accepts. Opens no connection and never prints a connection string.

```
$ db-info dbs
shop	(default)
```

### `check`

Verifies the connection. `is_datawriter` and `updateability` show whether the login could write if something tried.

```
$ db-info check
source        user-secrets db-info / ConnectionStrings:shop
server        127.0.0.1,32768
database      Shop
auth          SQL login as 'readme_reader'
intent        ReadOnly
encrypt       True, TrustServerCertificate=True

[row 1]
server: sql01
database: Shop
login: readme_reader
version: 16.0.4315.2
visible_tables: 5
is_datawriter: 0
updateability: READ_WRITE
(1 row)
OK: connection succeeded and the catalog is readable.
```

### `find [pattern]`

Objects by name. `--type table,view,proc,function,trigger,synonym,sequence,type` narrows it.

```
$ db-info find %Order%
schema	object	type
dbo	fnOrderTotal	SQL_SCALAR_FUNCTION
dbo	GetCustomerOrders	SQL_STORED_PROCEDURE
dbo	MarkOrderShipped	SQL_STORED_PROCEDURE
dbo	Order	USER_TABLE
dbo	OrderLine	USER_TABLE
dbo	vCustomerOrderTotals	VIEW
(6 rows)
```

```
$ db-info find % --type proc,function,view
schema	object	type
dbo	fnOrderTotal	SQL_SCALAR_FUNCTION
dbo	GetCustomerOrders	SQL_STORED_PROCEDURE
dbo	MarkOrderShipped	SQL_STORED_PROCEDURE
dbo	vCustomerOrderTotals	VIEW
(4 rows)
```

### `findcol <pattern>`

Tables and views with a column whose name matches.

```
$ db-info findcol %Price%
object	kind	column	type	nullable
dbo.OrderLine	USER_TABLE	UnitPrice	decimal(10,2)	NO
dbo.Product	USER_TABLE	UnitPrice	decimal(10,2)	NO
(2 rows)
```

### `rowcounts [pattern]`

Approximate row count per table from partition statistics, largest first. Scans nothing.

```
$ db-info rowcounts
table	rows
dbo.OrderLine	7
dbo.Order	5
dbo.Customer	4
dbo.Product	3
(4 rows)
```

### `columns <table>`

Type, nullability, identity or computed, primary key, default, foreign key target, and the `MS_Description` text.

```
$ db-info columns Customer
-- dbo.Customer
pos	name	type	nullable	extra	key	default	fk	description
1	CustomerId	int	NO	IDENTITY	PK			
2	Email	nvarchar(256)	NO					Login email, unique per customer
3	DisplayName	nvarchar(100)	YES					
4	Region	char(2)	NO					ISO 3166 country code
5	CreatedAt	datetime2(0)	NO			(sysutcdatetime())		
(5 rows)
```

```
$ db-info columns OrderLine
-- dbo.OrderLine
pos	name	type	nullable	extra	key	default	fk	description
1	OrderId	int	NO		PK		dbo.Order.OrderId	
2	LineNumber	int	NO		PK			
3	ProductId	int	NO				dbo.Product.ProductId	
4	Quantity	int	NO					
5	UnitPrice	decimal(10,2)	NO					
6	LineTotal	decimal(21,2)	YES	COMPUTED		= ([Quantity]*[UnitPrice])		
(6 rows)
```

### `indexes <table>`

Each index with its kind, key columns, included columns and filter.

```
$ db-info indexes Order
-- dbo.Order
name	kind	keys	include	filter
PK_Order	clustered, primary key	OrderId		
IX_Order_CustomerId_OrderedAt	nonclustered	CustomerId, OrderedAt	Status	
IX_Order_Open	nonclustered	OrderedAt		([Status]<>'Shipped')
(3 rows)
```

### `sample <table>`

The first rows of a table or view, 10 unless `--max` says otherwise. The rows are real data.

```
$ db-info sample Customer --max 3
-- dbo.Customer, first rows in no guaranteed order
CustomerId	Email	DisplayName	Region	CreatedAt
1	ada@example.com	Ada	GB	2026-01-04 00:00:00
2	grace@example.com	Grace	US	2026-02-11 00:00:00
3	linus@example.com	NULL	FI	2026-03-20 00:00:00
(rows 1-3 shown; more exist. Continue with --offset 3)
```

### `values <table> <column>`

A column's distinct values with row counts, most frequent first. It scans the table.

```
$ db-info values Order Status
-- dbo.Order.Status, most frequent first
value	rows
Shipped	3
Pending	2
(2 rows)
```

### `object <name>`

The definition of a procedure, view or function. `--grep` and `--lines` read part of a long body with line numbers.

```
$ db-info object fnOrderTotal
CREATE FUNCTION dbo.fnOrderTotal (@OrderId int) RETURNS decimal(12,2) AS
BEGIN
  RETURN (SELECT SUM(LineTotal) FROM dbo.OrderLine WHERE OrderId = @OrderId);
END

(5 lines)
```

```
$ db-info object GetCustomerOrders --grep Since
3:   @Since datetime2(0) = NULL,
11:   WHERE o.CustomerId = @CustomerId AND (@Since IS NULL OR o.OrderedAt >= @Since)
(2 matching lines in 1-15 of 15)
```

### `deps <name>`

What a procedure, view or function references, with read or write access for tables. Dynamic SQL and temp tables do not appear.

```
$ db-info deps GetCustomerOrders
-- dbo.GetCustomerOrders
object	type	access
dbo.Order	USER_TABLE	read
dbo.OrderLine	USER_TABLE	read
(2 rows)
```

```
$ db-info deps MarkOrderShipped
-- dbo.MarkOrderShipped
object	type	access
dbo.Order	USER_TABLE	read+write
(1 row)
```

### `refs <name>`

What references an object: routines, views, triggers and incoming foreign keys.

```
$ db-info refs Customer
-- objects referencing dbo.Customer
object	type
dbo.Order(CustomerId)	FOREIGN_KEY
dbo.vCustomerOrderTotals	VIEW
(2 rows)
```

### `params <name>`

Parameters of a procedure or function. A scalar function's return type shows as `(return)`. Default values are not stored by SQL Server for T-SQL parameters, so `object --grep` finds them.

```
$ db-info params GetCustomerOrders
-- dbo.GetCustomerOrders
pos	name	type	mode
1	@CustomerId	int	
2	@Since	datetime2(0)	
3	@Total	decimal(12,2)	OUTPUT
(3 rows)
```

```
$ db-info params fnOrderTotal
-- dbo.fnOrderTotal
pos	name	type	mode
0	(return)	decimal(12,2)	
1	@OrderId	int	
(2 rows)
```

### `returns <proc>`

The first result set of a procedure, described by the server without running it. The login needs `EXECUTE` on the procedure; without it the command exits 1 with the server's permission error. It also exits 1 when the shape depends on a temp table or dynamic SQL.

```
$ db-info returns GetCustomerOrders
-- dbo.GetCustomerOrders, first result set
pos	name	type	nullable	source
1	OrderId	int	NO	dbo.Order.OrderId
2	Status	varchar(20)	NO	dbo.Order.Status
3	OrderedAt	datetime2(0)	NO	dbo.Order.OrderedAt
4	OrderTotal	decimal(38,2)	YES	
(4 rows)
```

### `query "<SELECT ...>"`

One read-only `SELECT`, for questions no command above answers. See [Denied queries](#denied-queries) and [Code a read can reach](#code-a-read-can-reach) for what is refused.

```
$ db-info query "SELECT Region, COUNT(*) AS Customers FROM dbo.Customer GROUP BY Region ORDER BY Customers DESC"
Region	Customers
US	2
FI	1
GB	1
(3 rows)
```

### Errors

A name that does not resolve exits 1 with a suggestion.

```
$ db-info columns Ordr
No object 'Ordr' in this database. Try: find %Ordr%
```

## Options

| Option | Effect |
|---|---|
| `--db NAME` | the configured database to use; needed when more than one is configured |
| `--max N` | rows per result set, default 200 |
| `--offset N` | skip N rows first |
| `--max-chars N` | output budget in characters, default 20000, `0` for none |
| `--width N` | clip cells over N characters, default 60, `0` never clips |
| `--format F` | `auto`, `tsv`, `grid`, or `vertical` |
| `--lines A-B` | `object` only: numbered lines A to B |
| `--grep TEXT` | `object` only: numbered lines containing TEXT |
| `--type K[,K]` | `find` only: restrict to these kinds of object |
| `--out FILE` | write the whole result to FILE as tab-separated text and print a 5-row preview |
| `--allow-external-code` | `sample`, `values`, `query` only: skip the check described under [Code a read can reach](#code-a-read-can-reach) |

`--format grid` aligns the columns for reading:

```
$ db-info columns Order --format grid
-- dbo.Order
pos  name        type          nullable  extra     key  default      fk                       description
---  ----------  ------------  --------  --------  ---  -----------  -----------------------  -----------
1    OrderId     int           NO        IDENTITY  PK
2    CustomerId  int           NO                                    dbo.Customer.CustomerId
3    Status      varchar(20)   NO                       ('Pending')
4    OrderedAt   datetime2(0)  NO
(4 rows)
```

`--out` writes the unclipped result to a file that Claude then searches without touching the database again:

```
$ db-info sample Customer --out customers.tsv
-- dbo.Customer, first rows in no guaranteed order
CustomerId	Email	DisplayName	Region	CreatedAt
1	ada@example.com	Ada	GB	2026-01-04 00:00:00
2	grace@example.com	Grace	US	2026-02-11 00:00:00
3	linus@example.com	NULL	FI	2026-03-20 00:00:00
4	margaret@example.com	Margaret	US	2026-05-02 00:00:00
(4 rows, 5 columns written to /home/me/customers.tsv; first 4 shown)
```

## Denied queries

`query` parses its text with Microsoft's T-SQL parser before a connection opens, and exits 2 unless the text is exactly one `SELECT`, optionally behind a `WITH`. Each row below is a real refusal; the second column is the message after `Refused:`.

```
$ db-info query "UPDATE dbo.Customer SET Region = 'XX' WHERE CustomerId = 1"
Refused: it parses as UpdateStatement; only SELECT (optionally with a WITH-CTE) is allowed.
The `query` command runs a single read-only SELECT only.
```

| Query | Refusal |
|---|---|
| `UPDATE dbo.Customer SET Region = 'XX' WHERE CustomerId = 1` | it parses as UpdateStatement; only SELECT (optionally with a WITH-CTE) is allowed. |
| `DELETE FROM dbo.OrderLine` | it parses as DeleteStatement; only SELECT (optionally with a WITH-CTE) is allowed. |
| `INSERT dbo.Product VALUES (4, 'CAP-01', 'Cap', 12.00)` | it parses as InsertStatement; only SELECT (optionally with a WITH-CTE) is allowed. |
| `DROP TABLE dbo.OrderLine` | it parses as DropTableStatement; only SELECT (optionally with a WITH-CTE) is allowed. |
| `EXEC dbo.MarkOrderShipped @OrderId = 1000` | it parses as ExecuteStatement; only SELECT (optionally with a WITH-CTE) is allowed. |
| `SELECT * INTO dbo.CustomerCopy FROM dbo.Customer` | SELECT ... INTO creates a table. |
| `SELECT 1; SELECT 2` | only a single statement is allowed. |
| `SELECT * FROM dbo.Customer; DELETE FROM dbo.Customer` | only a single statement is allowed. |
| `SELECT * FROM dbo.[Order] WITH (UPDLOCK)` | contains the UPDLOCK table hint, which blocks writers. |
| `SELECT * FROM dbo.[Order] WITH (TABLOCKX, HOLDLOCK)` | contains the TABLOCKX table hint, which blocks writers. |
| `SELECT dbo.fnOrderTotal(1000)` | contains a call to dbo.fnOrderTotal, which may be a user-defined function. |
| `SELECT * FROM OPENROWSET('SQLNCLI', 'Server=other;Trusted_Connection=yes', 'SELECT 1')` | contains OPENROWSET. |
| `SELECT * FROM OPENQUERY(LinkedSrv, 'SELECT 1')` | contains OPENQUERY. |
| `SELECT NEXT VALUE FOR dbo.OrderSeq` | contains NEXT VALUE FOR, which advances a sequence. |
| `WITH t AS (SELECT * FROM dbo.Customer) DELETE FROM t` | it parses as DeleteStatement; only SELECT (optionally with a WITH-CTE) is allowed. |
| `SELECT * FROM dbo.Customer WHERE` | does not parse as T-SQL (line 1, column 33: Unexpected end of file occurred.) |
| `BEGIN TRAN; SELECT 1; COMMIT` | only a single statement is allowed. |

The parser tells keywords from string literals and comments, so these run:

```
$ db-info query "SELECT * FROM dbo.[Order] WITH (NOLOCK) WHERE Status = 'Pending'"
OrderId	CustomerId	Status	OrderedAt
1001	1	Pending	2026-11-30 00:00:00
1004	4	Pending	2026-12-10 00:00:00
(2 rows)
```

```
$ db-info query "SELECT 'DELETE FROM dbo.Customer' AS LooksDangerous -- DROP TABLE x"
LooksDangerous
DELETE FROM dbo.Customer
(1 row)
```

## Code a read can reach

Reading a view runs the functions it calls, and the rolled-back transaction cannot undo what CLR code, an extended stored procedure or a remote query does. So before `sample`, `values` or `query` reads anything, db-info follows what the objects being read reach (views, functions, computed columns, local synonyms and schema-bound security policies) and parses the body of every view and function on the way. It refuses with exit 2 when it finds:

- CLR code.
- `EXEC` inside a function, which can only call an extended stored procedure such as `xp_cmdshell`. SQL Server records no dependency for an unqualified call, so the body is parsed.
- `OPENQUERY`, `OPENROWSET` or `OPENDATASOURCE` in a view or function.
- A reference to another database or server, which the check cannot follow.
- A security policy without `SCHEMABINDING`, whose predicate functions are not recorded.
- A view, function or computed column whose definition the login cannot read: encrypted, or the login lacks `VIEW DEFINITION`.

For these examples the sample database also has views over functions that call `xp_cmdshell` or read a table in another database:

```
$ db-info sample vShellU
Refused: reading dbo.vShellU may run code whose effects the rolled-back transaction cannot undo:
  dbo.fnShellU runs EXEC, which in a function can only call an extended stored procedure
Rerun with --allow-external-code only if the user approves running it.
```

```
$ db-info values vPriced PriceEur
Refused: reading dbo.vPriced may run code whose effects the rolled-back transaction cannot undo:
  dbo.fnRate reads Other.dbo.Rate, outside this database, where the check cannot follow it
Rerun with --allow-external-code only if the user approves running it.
```

```
$ db-info query "SELECT * FROM dbo.vShellQ"
Refused: running the query may run code whose effects the rolled-back transaction cannot undo:
  dbo.fnShellQ runs EXEC, which in a function can only call an extended stored procedure
  dbo.fnShellQ reads master.dbo.xp_cmdshell, outside this database, where the check cannot follow it
Rerun with --allow-external-code only if the user approves running it.
```

A login without `VIEW DEFINITION` cannot see inside even a harmless view, so the check refuses it:

```
$ db-info sample vCustomerOrderTotals
Refused: reading dbo.vCustomerOrderTotals may run code whose effects the rolled-back transaction cannot undo:
  dbo.vCustomerOrderTotals has no readable definition (encrypted, or the login lacks VIEW DEFINITION), so what it runs cannot be checked
Rerun with --allow-external-code only if the user approves running it.
```

`--allow-external-code` skips the check. The `db-info` skill tells Claude to show you the findings and pass the flag only after you agree:

```
$ db-info sample vCustomerOrderTotals --max 1 --allow-external-code
-- dbo.vCustomerOrderTotals, first rows in no guaranteed order
CustomerId	Email	Orders	Spent
1	ada@example.com	2	40.25
(rows 1-1 shown; more exist. Continue with --offset 1)
```

The check sees only what the catalog records and the login can read, so a login limited to `db_datareader` plus `VIEW DEFINITION` remains the only control the server enforces.

## Verifying a download

Each release lists the SHA-256 of its archive in `SHA256SUMS`; the toolchest entry pins the same hash, and Claude Code refuses an archive that does not match.
