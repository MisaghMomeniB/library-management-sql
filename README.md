# Library Management SQL

A relational MySQL schema for a library catalog, circulation and membership system.

## Requirements

MySQL 8.0.16+ for enforced CHECK constraints; mysql CLI.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/library-management-sql.git
cd library-management-sql
mysql -u YOUR_USER -p < schema/create_tables.sql
mysql -u YOUR_USER -p library_db < data/sample_data.sql
```

## Features and usage

The schema creates library_db and ten tables: authors, categories, publishers, books, members, loans, penalties, staff, book_reviews and reservations. Books reference catalog entities; loans and reservations link members to books; penalties reference loans. ISBN and member/staff emails have uniqueness constraints. Reviews constrain ratings to 1–5.

## Project structure

schema/create_tables.sql — DDL; data/sample_data.sql — example records; LICENSE — terms.

## Limitations and development notes

Run on a disposable database first: table creation is not fully repeatable. Copy counts, loan status, overdue calculations and penalties are not automatically synchronized by the schema; implement transactional business rules separately.

## Contributing

Report issues with reproducible steps and submit focused pull requests describing the change and validation performed. Respect existing project licenses and attribution.
