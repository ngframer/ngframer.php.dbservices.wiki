Error Code Category Table. Use this table to identify the error/exception cause. This provides a broad reasons for the error/exception thrown by the package.  


***


| Category                              | Error Code Range  | Description                                                                      |
|---------------------------------------|-------------------|----------------------------------------------------------------------------------|
| Class Not Found                       | 4001000 - 4001999 | Errors related to missing classes.                                               |
| Variable Not Defined                  | 4002000 - 4002999 | Errors related to missing variables or configuration values.                     |
| Database Connection Errors            | 4004000 - 4004999 | Errors related to establishing a connection to the database.                     |
| SQL Client Connection Errors          | 4005000 - 4005999 | Errors related to SQL client's inability to establish a connection.              |
| Query Preparation Errors              | 4007000 - 4007999 | Errors related to preparing a query for execution.                               |
| Binding Parameter Errors              | 4008000 - 4008999 | Errors related to binding parameters to a prepared statement.                    |
| Query Execution Errors                | 4012000 - 4012999 | Errors related to executing a query or prepared statement.                       |
| Fetching Result Errors                | 4013000 - 4014999 | Errors related to fetching data from a query result.                             |
| Data Binding/Fetching Errors          | 4015000 - 4015999 | Errors related to data type validation or assignment during binding or fetching. |
| Data Type and Value Validation Errors | 4016000 - 4016999 | Errors related to data type validation or value range errors.                    |
| Syntax Errors                         | 4022000 - 4022999 | Errors related to SQL syntax.                                                    |
| Table and View Related Errors         | 4023000 - 4023999 | Errors related to missing or invalid tables or views.                            |
| General Errors                        | 4020000 - 4020999 | Unknown or general errors that don't fit into other categories.                  |
| Transaction Management Errors         | 4003000 - 4003999 | Errors related to starting, committing, or rolling back transactions.            |
| Constraint Violation Errors           | 4019000 - 4019999 | Errors related to violating database constraints like NOT NULL or UNIQUE.        |
| Insufficient Privilege Errors         | 4026000 - 4026999 | Errors related to lacking permissions to execute a specific action.              |
| Cursor Related Errors                 | 4043000 - 4043999 | Errors related to database cursors.                                              |
| Identifier Related Errors             | 4044000 - 4044999 | Errors related to database identifiers like table or column names.               |
| Column Related Errors                 | 4045000 - 4045999 | Errors related to column definitions.                                            |
| Database Object Not Found Errors      | 4047000 - 4047999 | Errors related to missing database objects like tables or views.                 |
| Parameter Related Errors              | 4048000 - 4048999 | Errors related to undefined or duplicate parameters.                             |
| Memory Management Errors              | 4034000 - 4034999 | Errors related to memory management issues.                                      |
| Handle Limit Exceeded Errors          | 4035000 - 4035999 | Errors related to exceeding the limit on the number of handles.                  |
| Data Too Long Errors                  | 4025000 - 4025999 | Errors related to exceeding the maximum allowed length of data.                  |

As for now, this is not stable and might change later in future. Once we reach stability, we shall remove the end message. Thank you for your understanding.