## JDBC Basics

* All column / row index starts with 1 (NOT 0)
* Method createStatement is overloaded:

1. createStatement()
2. createStatement​(int resultSetType, int resultSetConcurrency)
3. createStatement​(int resultSetType, int resultSetConcurrency, int resultSetHoldability)

* There are 3 ResultSet types: TYPE_FORWARD_ONLY, TYPE_SCROLL_INSENSITIVE and TYPE_SCROLL_SENSITIVE.
* ResultSet concur types: CONCUR_READ_ONLY and CONCUR_UPDATABLE.
* Please note: there is no need to invoke `con.commit();` method as by default Connection object is in auto-commit mode.

* Please note, If the cursor is at insert row and refreshRow() or updateRow() or deleteRow() method is called, then SQLException is thrown.
* A JDBC drive must provide implementation for Driver, Statement, PreparedStatement, CallableStatement, ResultSet and Connection interfaces.
* Starting with JDBC 4, there is no need to manually load the driver class. For JDBC 3 drivers, java.lang.Class.forName method is used to load the driver class.

* Table Rows

| ID  | FIRST  | LAST  | SALARY   
|---|---|---|---|
| 101  | John  | Smith  | 12000  |  
| 102 | Sean  | Smith  | 15000  |  
| 103  | Regina  | Williams   | 15500  | 
| 104 |  Natasha | George | 14600 |
| 105 | Gui | Amy | 14600 |

### absolute vs relative

* rs.absolute(2) -> Move 2nd Row
* rs.relative(2) -> Move 2 records forward from the current position
* rs.absolute(-1) -> Move to the last Row
* rs.relative (-3) -> Move 3 records backwards from the current position
* rs.afterLast() -> Move end of the result set after last row
* rs.beforeFirst() -> Move front of the result set before first row

### setNull

<pre>
void setNull(int parameterIndex,
           int sqlType)
             throws SQLException
</pre>

Sets the designated parameter to SQL NULL.

Note: You must specify the parameter's SQL type.

Parameters:
* parameterIndex - the first parameter is 1, the second is 2, ...
* sqlType - the SQL type code defined in **java.sql.Types**