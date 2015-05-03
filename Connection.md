### Overview

Connection objects manage connections to the database. Each manages a single ODBC HDBC (database connection handle).

Connections are created through the module's `connect()` function, e.g.:

`myconnection = pyodbc.connect(myconnectionstring, autocommit=True)`

For reference, the Python DB API for connections is [here](https://www.python.org/dev/peps/pep-0249/#connection-objects).

### Attributes
#### autocommit
True if the connection is in autocommit mode, False otherwise. As per the [Python DB API](https://www.python.org/dev/peps/pep-0249/), the default value is False (even though the standard ODBC default value is [True](https://msdn.microsoft.com/en-us/library/ms131281.aspx)). This value can be changed on a connection dynamically, and all subsequent SQL statements will use the new setting.

#### searchescape
The ODBC search pattern escape character, as returned by SQLGetInfo(SQL\_SEARCH\_PATTERN\_ESCAPE), used to escape special characters such as '%' and ''. These are driver specific.

#### timeout
The timeout value, in seconds, for an individual SQL query. Use zero, the default, to disable.

The timeout is applied to all cursors created by the connection, so it cannot be changed for a specific cursor or SQL statement. If a query timeout occurs, the database should raise an OperationalError exception with SQLSTATE HYT00 or HYT01.

Note, this attribute affects only SQL queries. To set the timeout for the actual connection process, use the `timeout` keyword of the `pyodbc.connect()` function.

### Functions
#### cursor()

Returns a new Cursor object using the connection.

`mycursor = cnxn.cursor()`

pyodbc supports multiple cursors per connection but your database may not.

#### commit()
Commits any pending transactions to the database.

`cnxn.commit()`

Note, this will commit the updates from ALL the cursors created from this connection.

Pending transactions are automatically rolled back when a connection is closed, so be sure to call this.

#### rollback()
Causes the the database to roll back to the start of any pending transaction.

`cnxn.rollback()`

You can call this even if no work has been performed on the cursor, allowing it to be used in finally statements, etc.

#### close()
Closes the connection.  Any uncommitted transactions will be rolled back.

`cnxn.close()`

Connections are automatically closed when they are deleted, but you should call this if the connection is referenced in more than one place.

Trying to use a connection after it has been closed will result in a ProgrammingError exception.

#### getinfo()
This function is not part of the Python DB API.

Returns general information about the driver and data source associated with a connection by calling [SQLGetInfo](https://msdn.microsoft.com/en-us/library/ms711681.aspx), e.g.:

`data_source_name = cnxn.getinfo(pyodbc.SQL_DATA_SOURCE_NAME)`

See Microsoft's SQLGetInfo [documentation](https://msdn.microsoft.com/en-us/library/ms711681.aspx "SQLGetInfo function") for the types of information available.



#### execute()
This function is not part of the Python DB API.

Creates a new Cursor object, calls its execute method, and returns the new cursor.

`num_products = cnxn.execute("SELECT COUNT(*) FROM product")`

See Cursor.execute() for more details. This is a convenience method that is not part of the DB API. Since a new Cursor is allocated by each call, this should not be used if more than one SQL statement needs to be executed.

#### add_output_converter()

Register an output converter function that will be called whenever a value with the given SQL type is read from the database.

`add_output_converter(sqltype, func)`

* sqltype: the integer SQL type value to convert, which can be one of the defined standard constants (e.g. pyodbc.SQL_VARCHAR) or a database-specific value (e.g. -151 for the SQL Server 2008 geometry data type).
* func: the converter function which will be called with a single parameter, the value, and should return the converted value. If the value is NULL, the parameter will be None. Otherwise it will be a Python string.

#### clear_output_converters()

Removes all output converter functions.

### Database Transaction Management

It is important to understand that database transactions are never explicitly started or ended when using pyodbc.  A database transaction is implicitly opened when a Connection object is created (with `pyodbc.connect()`) and the transaction is committed or rolled-back using `commit()` or `rollback()` on the connection. Bear in mind too, that each database transaction may include the effects of multiple SQL statements, where each SQL statement is executed using the `Cursor.execute()` function.  Hence, the equivalent of the following SQL:
```
BEGIN TRANSACTION
  UPDATE T1 SET ...
  DELETE FROM T1 WHERE ...
  INSERT INTO T1 VALUES ...
END TRANSACTION
```
in Python would be:
```python
# it's important that autocommit is set False on the connection (although that isal
cnxn = pyodbc.connect('mydsn', autocommit=False)
crsr = cnxn.cursor()
crsr.execute("UPDATE T1 SET ...")
crsr.execute("DELETE FROM T1 WHERE ...")
crsr.execute("INSERT INTO T1 VALUES ...")
cnxn.commit()
```
As you can see, transactions are managed from the Connection level, not the Cursor level.  There is a convenience function `commit()` on the Cursor object but that simply calls `commit()` on the cursor's parent Connection object.  When `commit()` is called on a connection, all executed SQL statements from ALL the cursors on that connection are committed (similarly for `rollback()`).  When Connection objects go out of scope, they are automatically deleted, and that deletion process includes issuing a `rollback()` on the connection.

### Using connection objects with the Python context manager
The Python context manager construction can be used with connection objects, for example:
```python
with pyodbc.connect('mydsn') as cnxn:
    do_stuff
```    
This is the equivalent of:
```python
cnxn = pyodbc.connect('mydsn')
do_stuff
if not cnxn.autocommit:
    cnxn.commit()  
```