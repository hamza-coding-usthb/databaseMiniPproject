# University Database Mini-Project: Bank Management System

This repository contains the source code for a university mini-project for a database course. The project demonstrates the implementation of a banking system using two different database paradigms: an Object-Relational model in Oracle SQL and a NoSQL Document model in MongoDB.

## Project Overview

The goal of this project is to model and query data for a banking institution. The system manages branches (`Succursale`), agencies (`Agence`), clients, accounts (`Compte`), loans (`Pret`), and transactions (`Operation`).

The project is divided into two main parts:
1.  **Part 1: Oracle Object-Relational Database**: A structured database built using Oracle's object-relational features, including custom types, nested tables, and object references.
2.  **Part 2: MongoDB NoSQL Database**: A flexible, denormalized database using MongoDB to store and query loan information in a document-oriented structure.

---

## Part 1: Oracle Object-Relational Database

This part uses Oracle SQL to create a robust and structured representation of the bank's data. It leverages object-oriented concepts within a relational database.

### Schema and Design

The database is built around custom object `TYPE`s that represent the core entities of the bank. Relationships are managed using `REF` pointers and nested tables.

**Object Types:**
*   `SuccursaleType`: Represents a main branch, containing a nested table of agency references.
*   `AgenceType`: Represents a local agency, linked to a `Succursale` and containing a nested table of account references.
*   `ClientType`: Represents a bank client, containing a nested table of their account references.
*   `CompteType`: The central account object, linking a client to an agency and holding nested tables for loans and operations.
*   `PretType`: Represents a loan taken on an account.
*   `OperationType`: Represents a transaction (deposit/withdrawal) on an account.

**Key Features:**
*   **Object-Relational Mapping**: Entities are defined as objects, providing a clear and modular structure.
*   **Nested Tables**: Relationships (one-to-many) are modeled using nested tables (e.g., an `Agence` holds a table of its `Comptes`).
*   **Object References (`REF`)**: `REF` pointers are used to link objects, such as linking an `Agence` to its parent `Succursale`.
*   **Member Functions**: Methods are embedded within the object types to perform calculations, such as `countMainAgences()` in `SuccursaleType` and `montantGlobalPret()` in `AgenceType`.
*   **Procedures**: Stored procedures like `update_solde_after_borrow` and `ajoutCmptPretProcedure` are used to encapsulate business logic and maintain data integrity when creating new loans or operations.

### Setup and Usage

1.  **Environment**: An Oracle SQL database environment is required.
2.  **Execution**: Run the entire `BdaProjet.sql` script. This script will:
   *   Create the necessary `TABLESPACE` and `USER`.
   *   Define all the object `TYPE`s.
   -   Create the `TABLE`s based on the defined types.
   -   Insert a comprehensive set of sample data for all entities.
   -   Execute several example queries and procedures to demonstrate functionality.

The end of the SQL file contains various `SELECT` queries that showcase how to retrieve data from this object-relational structure.

---

## Part 2: MongoDB NoSQL Database

This part reimagines the data model using a document-based NoSQL approach with MongoDB. It focuses on loan data, demonstrating the flexibility of a denormalized structure.

### Data Model

Instead of multiple related tables, this part uses a single collection named `pret`. Each document in this collection represents a single loan and contains all related information within it.

**`pret` Document Structure:**
Each loan document is self-contained, embedding the account, client, agency, and branch information directly inside it. This denormalization is designed to make read queries for loan data extremely fast, as it avoids the need for joins.

```json
{
  "NumPret": "1",
  "montantPret": 5000,
  "dateEffet": "2024-05-02",
  "typePret": "ANSEJ",
  "compte": {
    "NumCompte": "1010012311",
    "Solde": 10000,
    "client": {
      "NumClient": "CL00167851",
      "NomClient": "John Doe"
    },
    "agence": {
      "NumAgence": "101",
      "nomAgence": "Main Street Branch",
      "succursale": {
        "NumSucc": "1",
        "region": "NORD"
      }
    },
    "Operations": [
      {
        "NumOperation": "OP001",
        "NatureOperation": "Dépôt"
      }
    ]
  }
}
```

### Setup and Usage

1.  **Environment**: A running MongoDB instance and the `mongo` shell.
2.  **Execution**: The `pret.json` file is a JavaScript script designed to be run in the `mongo` shell.
3.  **Functionality**: The script performs the following actions:
    *   Connects to a database named `bank`.
    *   Creates a collection named `pret`.
    *   Inserts 36 sample loan documents into the collection.
    *   Runs a series of queries to demonstrate data retrieval and manipulation.

**Example Queries in the Script:**
*   **Query 1 & 2**: Simple `find()` operations to filter loans based on agency or region.
*   **Query 3**: An aggregation pipeline (`$group`, `$sort`, `$out`) to count the number of loans per agency.
*   **Query 4**: Finding all "ANSEJ" loans and inserting them into a new `pret-ansej` collection.
*   **Query 5**: Projecting specific fields for clients of type "Particulier".
*   **Query 6**: An `updateMany()` operation to increase the installment amount for old loans.
*   **Query 7**: A `mapReduce` operation to count loans per agency (an alternative to the aggregation pipeline).
*   **Query 8**: A complex aggregation query to find withdrawal operations for "Entreprise" clients within a specific date range.

