This week I learned about DML (Data Manipulation Language) keywords: UPDATE, INSERT INTO, and DELETE FROM. Unlike DDL (Data Definition Language), which changes the structure of a database (tables, columns, schemas), DML changes the contents of the data.

I also learned how to maintain referential integrity when deleting data. One useful tool for this is ON DELETE CASCADE: when a row is deleted in the primary table, any rows in other tables that reference it via a foreign key are automatically deleted too. An example of ON DELETE CASCADE is as follows:

