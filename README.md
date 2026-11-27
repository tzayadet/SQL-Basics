<p align="center"><a href="docs/index.html"><img src="https://raw.githubusercontent.com/tzayadet/CTF/main/docs/assets/ctf-arena.png?v=embroidered" alt="Bandera morada y radar de la serie CTF Arena" width="100%"></a></p>

<h1 align="center">SQL Basics</h1>

<p align="center">
  <a href="docs/index.html"><img src="https://img.shields.io/badge/Ver-Portada-CCFA59?style=for-the-badge&amp;labelColor=161322" alt="Ver el HTML"></a>
  <a href="https://tzayadet.github.io/CTF/"><img src="https://img.shields.io/badge/Serie-CTF%20Arena-BE9BFC?style=for-the-badge&amp;labelColor=161322" alt="CTF Arena"></a>
</p>

Reuní apuntes y consultas para practicar filtros, ordenación y operaciones sobre datos de ejemplo.

## Apuntes y ejercicios

| Práctica | Objetivo | Archivo |
| --- | --- | --- |
| Apuntes de SQL | Consulto la sintaxis y repaso cómo se combinan las cláusulas. | [Ver](apuntes-sql.md) |
| Filtrado por edad | Devuelve todas las columnas de las personas mayores de 50 años. | [Ver](sql-basics-where-order-by.sql) |
| Operaciones SQL I | Agrupé las consultas por operación para revisar sus resultados. | [Ver](sql-operations-01.md) |
| Operaciones SQL II | Continué la práctica con consultas y operaciones relacionales. | [Ver](sql-operations-02.md) |

## Pasos

1. Elijo las columnas que necesito.
2. Aplico filtros y ordeno el resultado.
3. Contrasto las filas devueltas con el enunciado.

**Herramientas.** Motor SQL y esquema de práctica.

## Código

```sql
SELECT *
FROM people
WHERE age > 50
ORDER BY age DESC;
```

## Prácticas relacionadas

- [SQL Police Department](https://github.com/tzayadet/SQL-Police-Department)
- [Lost at SQL](https://github.com/tzayadet/SQL-Lost-at-SQL)

## Licencia

Consulta [LICENSE](LICENSE).
