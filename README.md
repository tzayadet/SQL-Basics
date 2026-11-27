<p align="center"><img src="https://raw.githubusercontent.com/tzayadet/CTF/main/docs/assets/ctf-arena.png?v=embroidered" alt="Bandera y radar de CTF Arena" width="100%"></p>

# SQL Basics

Reuní apuntes y consultas para practicar filtros, ordenación y operaciones relacionales.

[Ver la portada](docs/index.html) · [CTF Arena](https://tzayadet.github.io/CTF/)

## Contents

- [SQL notes](apuntes-sql.md): syntax notes and quick reference.
- [WHERE and ORDER BY](sql-basics-where-order-by.sql): introductory filtering and sorting exercise.
- [SQL operations 01](sql-operations-01.md) and [SQL operations 02](sql-operations-02.md): additional notes and exercises.

More focused exercises remain in their own repositories to avoid divergent copies:

- [SQL Lost at SQL](https://github.com/tzayadet/SQL-Lost-at-SQL)
- [SQL Police Department](https://github.com/tzayadet/SQL-Police-Department)

## Topics

- SELECT, WHERE and ORDER BY.
- DISTINCT and logical operators.
- Aggregate functions.
- GROUP BY and HAVING.
- Querying and analysing relational datasets.

## Run the exercises

Execute each query against the schema specified by its exercise in a compatible relational database management system. This repository contains notes and queries, not a complete database instance.

## Technology

- SQL
- Relational databases

## Showcase and deployment

The static showcase source is in `docs/`; GitHub Pages activation is required before it can be viewed publicly. It displays sample queries and links to study notes; it does not execute SQL in the browser.

The Pages workflow is defined in `.github/workflows/pages.yml` and publishes the static showcase.

## Scope

This is a learning repository. Query examples may require adaptation to the SQL dialect and schema used by a specific database.

## License

See [LICENSE](LICENSE).
