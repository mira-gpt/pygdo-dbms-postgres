# PyGDO DBMS: PostgreSQL

Draft provider for the `gdo.dbms` module slot. `DBMS.py` generates PostgreSQL
column definitions, foreign-key clauses, and separate index statements. The
optional connection helper uses [Psycopg 3](https://www.psycopg.org/psycopg3/docs/basic/install.html).

```sh
./gdo_adm.sh provide -m dbms pygdo-dbms-postgres --ssh
python -m unittest discover -s gdo/pygdo-dbms-postgres/test
```

Selecting this provider changes source files only. PyGDO startup, queries and
migrations are not yet wired to PostgreSQL. Identity columns still need a
primary-key declaration from a future table builder. MySQL collation and
unsigned constraints are not replicated automatically.
