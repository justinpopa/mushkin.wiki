# Database Functions

Functions for SQLite database operations.

**21 functions**

| Function | Description |
|----------|-------------|
| [DatabaseChanges](Lua-API-0.0.0-dev-DatabaseChanges) | Returns the number of rows modified by the most recent INSERT, UPDATE, or DELETE. |
| [DatabaseClose](Lua-API-0.0.0-dev-DatabaseClose) | Closes a database connection and releases all resources. |
| [DatabaseColumnName](Lua-API-0.0.0-dev-DatabaseColumnName) | Returns the name of a column from the prepared statement. |
| [DatabaseColumnNames](Lua-API-0.0.0-dev-DatabaseColumnNames) | Returns a table containing all column names from the prepared statement. |
| [DatabaseColumns](Lua-API-0.0.0-dev-DatabaseColumns) | Returns the number of columns in the result set of a prepared statement. |
| [DatabaseColumnText](Lua-API-0.0.0-dev-DatabaseColumnText) | Returns the value of a column as a string from the current row. |
| [DatabaseColumnType](Lua-API-0.0.0-dev-DatabaseColumnType) | Returns the SQLite data type of a column value from the current row. |
| [DatabaseColumnValue](Lua-API-0.0.0-dev-DatabaseColumnValue) | Returns the value of a column with appropriate Lua type from the current row. |
| [DatabaseColumnValues](Lua-API-0.0.0-dev-DatabaseColumnValues) | Returns a table containing all column values from the current row. |
| [DatabaseError](Lua-API-0.0.0-dev-DatabaseError) | Returns the error message from the most recent SQLite operation. |
| [DatabaseExec](Lua-API-0.0.0-dev-DatabaseExec) | Executes an SQL statement directly without preparing it. |
| [DatabaseFinalize](Lua-API-0.0.0-dev-DatabaseFinalize) | Finalizes (discards) a prepared statement and frees its resources. |
| [DatabaseGetField](Lua-API-0.0.0-dev-DatabaseGetField) | Convenience function that executes SQL, returns the first column of the first row. |
| [DatabaseInfo](Lua-API-0.0.0-dev-DatabaseInfo) | Returns information about a database connection. |
| [DatabaseLastInsertRowid](Lua-API-0.0.0-dev-DatabaseLastInsertRowid) | Returns the rowid of the last successful INSERT operation. |
| [DatabaseList](Lua-API-0.0.0-dev-DatabaseList) | Returns a table of all currently open database connection names. |
| [DatabaseOpen](Lua-API-0.0.0-dev-DatabaseOpen) | Opens or creates a SQLite database for use by Lua scripts. |
| [DatabasePrepare](Lua-API-0.0.0-dev-DatabasePrepare) | Prepares (compiles) an SQL statement for execution with parameters. |
| [DatabaseReset](Lua-API-0.0.0-dev-DatabaseReset) | Resets a prepared statement to the beginning, allowing re-execution. |
| [DatabaseStep](Lua-API-0.0.0-dev-DatabaseStep) | Executes the next step of a prepared statement. |
| [DatabaseTotalChanges](Lua-API-0.0.0-dev-DatabaseTotalChanges) | Returns the total number of rows modified since the database connection was opened. |

---

[[Back to API Index|Lua-API-0.0.0-dev]]