\# SQL Home Task – Day 1



\## 1. SQL

SQL stands for Structured Query Language. It is used to communicate with databases. We can use SQL to insert, retrieve, update and delete data.



\## 2. MySQL

MySQL is a Relational Database Management System (RDBMS). It is used to store and manage data in tables.



\## 3. RDBMS

RDBMS is a database management system that stores data in related tables. It helps maintain relationships between tables.



\## 4. MySQL Workbench

MySQL Workbench is a graphical tool used to connect to MySQL databases, write SQL queries and execute them.



\## 5. Client and Server

A client sends requests to a server. The server processes the requests and sends responses back to the client.



\## 6. Primary Key and Foreign Key

\- Primary Key: Uniquely identifies each record in a table.

\- Foreign Key: Connects one table with another table.



\## 7. TrustBank

TrustBank is a banking example used to understand how customer details, accounts and banking transactions are stored and connected using database tables.

\## 8. Banking Concepts



\- Savings Account: An account used by individuals to save money and receive salary.

\- Current Account: An account mainly used by businesses for frequent transactions.

\- Fixed Deposit (FD): Money deposited for a fixed period to earn interest.

\- CASA: Current Account and Savings Account deposits.

\- Credit: Money received into an account.

\- Debit: Money going out of an account.

\- UPI: Instant digital payment using mobile applications.

\- NEFT: A method of transferring money between bank accounts.

\- RTGS: A real-time bank transfer system generally used for large-value transactions.

\- IMPS: An instant money transfer service.

\- EMI: Equated Monthly Instalment paid every month for a loan.

\- NPA: Non-Performing Asset. A loan overdue for more than 90 days.

\- KYC: Know Your Customer. The process of verifying customer identity.

\- PAN: Permanent Account Number used for tax identification.

\- IFSC: A code used to identify a bank branch.



\## 9. Database Concepts



\- Data: Raw facts such as names, dates and amounts.

\- Information: Processed data that has meaning.

\- Database: An organised collection of related data.

\- Table: Data organised into rows and columns.

\- Row: A single record in a table.

\- Column: A field that describes a particular property.

\- DBMS: Software used to store and manage databases.

\- Query: A request written in SQL to perform an operation on a database.

\- Normalisation: Organising data into separate related tables to reduce duplication.



\## 10. TrustBank Database



TrustBank is a South Indian bank that moved its banking data into a MySQL database in 2024.



The six tables used in the TrustBank example are:



1\. Branches

2\. Customers

3\. Accounts

4\. Transactions

5\. Loans

6\. Cards



\### Table Relationships



\- One customer can have many accounts.

\- One branch can have many accounts.

\- One account can have many transactions.

\- One customer can have many loans.

\- One customer can have many cards.



Primary Keys and Foreign Keys connect these tables.



\### Data Quality Issues



TrustBank data may contain:



\- Duplicate customer records.

\- Different spellings of city names.

\- Incorrect transaction amounts.

\- Invalid transaction dates.

\- Loans incorrectly classified as non-performing assets.



SQL can help identify these problems and analyse banking data.

