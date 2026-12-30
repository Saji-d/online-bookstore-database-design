<div align="center">
  <img src="assets/banner.svg" alt="Online Bookstore database design banner" width="100%">

  <p><code>Relational design for an online bookstore: ER diagram, normalization from UNF to 3NF and Oracle SQL with queries and views.</code></p>

  <p>
    <a href="https://github.com/Saji-d/online-bookstore-database-design"><img src="https://img.shields.io/badge/SOURCE-GitHub-0B0E1A?style=for-the-badge&logo=github&logoColor=EEF0FA" alt="Source on GitHub"></a>
    <a href="BookStore%20Management%20System.pdf"><img src="https://img.shields.io/badge/REPORT-PDF-0B0E1A?style=for-the-badge&logo=adobeacrobatreader&logoColor=22d3ee" alt="Project report PDF"></a>
    <img src="https://img.shields.io/badge/STATUS-Academic%20project-0B0E1A?style=for-the-badge&color=22d3ee" alt="Status academic project">
    <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-MIT-0B0E1A?style=for-the-badge&color=8B7CF6" alt="MIT licence"></a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Oracle%20SQL-0B0E1A?style=flat-square&logo=oracle&logoColor=8B7CF6" alt="Oracle SQL">
    <img src="https://img.shields.io/badge/ER%20Modeling-0B0E1A?style=flat-square&logo=diagramsdotnet&logoColor=9B8CFA" alt="ER modeling">
    <img src="https://img.shields.io/badge/Normalization-0B0E1A?style=flat-square&logo=databricks&logoColor=8B7CF6" alt="Normalization">
  </p>

  <p>
    <a href="#-overview">Overview</a> ·
    <a href="#-highlights">Highlights</a> ·
    <a href="#-preview">Preview</a> ·
    <a href="#-schema">Schema</a> ·
    <a href="#-normalization">Normalization</a> ·
    <a href="#-queries">Queries</a> ·
    <a href="#-getting-started">Getting Started</a> ·
    <a href="#-author">Author</a>
  </p>
</div>

<img src="assets/divider.svg" width="100%" alt="">

## ◈ Overview

This repository holds the **report** for a Database Systems course project: the design of a relational database for an online bookstore. The report covers the scenario, relationships and cardinality, an ER diagram, step-by-step normalization, `CREATE TABLE` statements for Oracle, sample data and queries with views.

It is a **design-focused academic project, not an application**. There is no front end and no runnable code in the repository. All SQL lives inside the PDF report (42 pages). The sample data uses invented customers, books and payments.

<img src="assets/divider.svg" width="100%" alt="">

## ◈ Highlights

<table>
  <tr>
    <td width="33%" valign="top"><b>Six entities</b><br>Customer, Order, Payment, Books, Author and Genre, with a composite address and a multi-valued phone number.</td>
    <td width="33%" valign="top"><b>Normalized in five passes</b><br>Customer-Order, Customer-Payment, Order-Books, Books-Author and Books-Genre, each taken UNF, 1NF, 2NF and 3NF.</td>
    <td width="33%" valign="top"><b>Oracle DDL</b><br>Tables with primary keys, <code>NOT NULL</code>, a unique email and foreign keys added through <code>ALTER TABLE</code>.</td>
  </tr>
  <tr>
    <td valign="top"><b>Sample data</b><br>Five rows per table, loaded with <code>INSERT</code> and linked with <code>UPDATE</code> statements.</td>
    <td valign="top"><b>Eight queries</b><br>Single-row functions, group functions, subqueries and joins.</td>
    <td valign="top"><b>Two views</b><br><code>BookOrdersView</code> and <code>CustomerPaymentsView</code> for simplified reporting.</td>
  </tr>
</table>

<img src="assets/divider.svg" width="100%" alt="">

## ◈ Preview

<div align="center">
  <img src="docs/preview.webp" alt="Database project cover" width="85%">
</div>

<br>

**ER diagram from the report** (Chen-style: entities, attributes and relationships):

<div align="center">
  <img src="docs/er-diagram.webp" alt="Entity-relationship diagram for the online bookstore" width="80%">
</div>

<img src="assets/divider.svg" width="100%" alt="">

## ◈ Schema

The report defines these relationships, redrawn here from its scenario and cardinality sections:

```mermaid
erDiagram
  CUSTOMER ||--o{ ORDERS : places
  CUSTOMER ||--o{ PAYMENT : makes
  ORDERS }o--o{ BOOKS : contains
  AUTHOR ||--o{ BOOKS : writes
  BOOKS }o--o{ GENRE : "belongs to"
  CUSTOMER {
    int Customer_ID PK
    varchar First_Name
    varchar Last_Name
    varchar Email UK
    varchar Phone_No
    varchar Address
  }
  ORDERS {
    int Order_ID PK
    date Order_Date
    number Total_Amount
  }
  PAYMENT {
    int Payment_ID PK
    number Amount
    date Payment_Date
    varchar Payment_Method
  }
  BOOKS {
    int Book_ID PK
    varchar Title
    date Publish_Date
    number Price
    number Stock
  }
  AUTHOR {
    int Author_ID PK
    varchar Author_Name
    clob Biography
  }
  GENRE {
    int Genre_ID PK
    varchar Genre_Name
  }
```

<details>
<summary>How the report implements the keys</summary>

The conceptual design has two many-to-many links (Order and Books, Books and Genre) and no junction tables. The report implements them with plain foreign-key columns added by `ALTER TABLE`: `Order` holds `Customer_ID` and `Book_ID`, `Books` holds `Order_ID`, `Author_ID` and `Genre_ID`, `Payment` holds `Customer_ID` and `Customer` also holds `Payment_ID` and `Order_ID`. That is enough for the one-book-per-order sample data, but a production schema would use junction tables for the many-to-many links. Phone numbers and the address are stored as single columns in the DDL even though the ER diagram treats them as multi-valued and composite.

</details>

<img src="assets/divider.svg" width="100%" alt="">

## ◈ Normalization

Each relationship is normalized separately, starting from an unnormalized form and splitting until no partial or transitive dependency remains.

```mermaid
flowchart LR
  A["UNF: all attributes in one relation"] --> B["1NF: remove multi-valued Phone_No"]
  B --> C["2NF: split by full key dependency"]
  C --> D["3NF: split City and House_Number from names and email"]
  D --> E["Finalization: merge duplicates into 11 relations"]
```

| Relationship | Result at 3NF |
| --- | --- |
| Customer places Order | Customer address, Customer phone, Customer identity and Order with `Customer_ID` |
| Customer makes Payment | Same customer relations and Payment with `Customer_ID` |
| Order contains Books | Order with `Book_ID` and Books with `Order_ID` |
| Books written by Author | Books with `Author_ID` and Author |
| Books belong to Genre | Books with `Genre_ID` and Genre |

After removing the duplicates that the separate passes produced, the report's **Optimization** step lists 11 final relations.

<img src="assets/divider.svg" width="100%" alt="">

## ◈ Queries

The report includes these query groups, all written for Oracle SQL:

| Group | Examples from the report |
| --- | --- |
| Single-row functions | Customer full name with `\|\|` concatenation and book count for one author |
| Group functions | Orders per customer with `COUNT` and `GROUP BY`, total payment amount with `SUM` |
| Subqueries | Books priced above `AVG(Price)` and customers who paid with Paypal |
| Joins | Book titles with author names and customers with payment methods |
| Views | `BookOrdersView` and `CustomerPaymentsView` |

```sql
SELECT Title
FROM Books
WHERE Price > (SELECT AVG(Price) FROM Books);
```

<img src="assets/divider.svg" width="100%" alt="">

## ◈ Tech Stack

| Layer | Technologies | Purpose |
| --- | --- | --- |
| Database | Oracle Database, SQL | `CREATE TABLE`, constraints, DML, queries and views |
| Modeling | ER diagram, relational normalization | Conceptual and logical design |
| Deliverable | PDF and DOCX report | 42-page write-up with all SQL |

<img src="assets/divider.svg" width="100%" alt="">

## ◈ Getting Started

There is nothing to build. Read the report, then copy the SQL from it into Oracle SQL Developer or SQL*Plus.

```text
BookStore Management System.pdf
  section 7   Table Creation and Constraints
  section 8   Data Insertion and Updating
  section 9   Query Writing
```

Run the sections in that order. Oracle treats `Order` as a reserved word, so the report quotes it as `"Order"` everywhere.

<img src="assets/divider.svg" width="100%" alt="">

## ◈ Author

**Sajidur Rahman Sajid**: Full-Stack Developer and AI engineer from Dhaka.<br>
BSc in CSE at American International University-Bangladesh (AIUB).

<p>
  <a href="https://www.sajidur.me"><img src="https://img.shields.io/badge/Portfolio-0B0E1A?style=flat-square&logo=googlechrome&logoColor=9B8CFA" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/sajidur-rahman-sajid/"><img src="https://img.shields.io/badge/LinkedIn-0B0E1A?style=flat-square&logo=linkedin&logoColor=8B7CF6" alt="LinkedIn"></a>
  <a href="https://github.com/Saji-d"><img src="https://img.shields.io/badge/GitHub-0B0E1A?style=flat-square&logo=github&logoColor=EEF0FA" alt="GitHub"></a>
  <a href="mailto:sajid.stem@gmail.com"><img src="https://img.shields.io/badge/Email-0B0E1A?style=flat-square&logo=gmail&logoColor=9B8CFA" alt="Email"></a>
</p>

<sub>A Database Systems course project, shared as it was built. Released under the MIT licence.</sub>
