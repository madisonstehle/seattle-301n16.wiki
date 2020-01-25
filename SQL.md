## Sources
- [A Primer on SQL](https://openlibra.com/en/book/download/a-primer-on-sql-3rd-edition)
- [Cheat Sheet](http://www.cheat-sheets.org/sites/sql.su/)
- [w3schools Try SQL](https://www.w3schools.com/sql/trysql.asp?filename=trysql_select_all)
- [SQL Bolt](https://sqlbolt.com/)

## Databases

> A database is nothing but a collection of organized data.

Database Management Systems (DBMS) is software used to manage a digital database, and almost all DBMS have an **Structured Query Language (SQL)** implementation. So, basically, SQL is a language for interacting with databases. In SQL: each row can be thought of as an _instance_ and columns are the _properties_ 

## Basic Syntax

```js
// "select" selection (aka "queries") for a specific columns
SELECT column, another_column, …
FROM mytable;

// Much like CSS Selectors, to select all columns, you can use a (*)
SELECT * 
FROM mytable;

// You can filter results with a "where" statement
SELECT column, another_column, …
FROM mytable
WHERE condition
    AND/OR another_condition //using operators to specify
    AND/OR …;
```
