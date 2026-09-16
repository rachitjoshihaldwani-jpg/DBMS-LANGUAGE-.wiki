A database is useful only when we can interact with the information stored inside it. Whether we want to create a table, retrieve records, update data, or control user permissions, we need a way to communicate with the database.

This is where DBMS languages come into the picture.

**What Are DBMS Languages?**

[DBMS Languages](https://www.tpointtech.com/dbms-language) are specialized commands used to define, access, manipulate, and control data in a database. They help users perform database operations without needing to understand how the data is physically stored.

SQL is the most commonly used language for interacting with relational databases.

The main categories of DBMS languages are DDL, DML, DCL, and TCL.

**1. Data Definition Language (DDL)**

DDL is used to define and modify the structure of a database. It works with objects such as tables, schemas, and indexes.

Common DDL commands include:

CREATE — Creates a database object.
ALTER — Modifies an existing object.
DROP — Removes a database object.
TRUNCATE — Removes all records from a table.
RENAME — Changes the name of an object.

For example:

CREATE TABLE Student (
    ID INT,
    Name VARCHAR(50)
);

This statement creates a table named Student.

**2. Data Manipulation Language (DML)**

DML is used to work with the data stored inside database tables. It allows users to insert, retrieve, update, and delete records.

Common DML commands include:

INSERT
SELECT
UPDATE
DELETE

Example:

INSERT INTO Student (ID, Name)
VALUES (1, 'Rachit');

This statement adds a new record to the Student table.

**3. Data Control Language (DCL)**

DCL manages access permissions and privileges in a database. It helps database administrators control what users are allowed to do.

The two commonly used DCL commands are:

GRANT — Gives permissions to a user.
REVOKE — Removes permissions from a user.

For example:

GRANT SELECT ON Student TO user1;

This gives user1 permission to retrieve data from the Student table.

**4. Transaction Control Language (TCL)**

TCL is used to manage transactions and control changes made by DML statements. It helps maintain database consistency.

Common TCL commands include:

COMMIT — Permanently saves a transaction.
ROLLBACK — Undoes changes since the last commit.
SAVEPOINT — Creates a point within a transaction to which you can roll back.

Example:

UPDATE Student
SET Name = 'Amit'
WHERE ID = 1;

COMMIT;

The COMMIT statement saves the update.

**Conclusion**

DBMS languages make it easier to interact with databases in a structured and controlled way. DDL manages the structure, DML works with the data, DCL controls permissions, and TCL manages transactions.

Understanding these four categories is an important step for anyone learning DBMS, SQL, or database development.