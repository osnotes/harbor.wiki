[Version Used](https://github.com/osnotes/harbor/tree/20170617)

For CRUD applications such as Harbor, modeling resources is the key design which typically includes 2 parts.

* Modeling the database
* Modeling the source code

### Source
Models in source could be found [here](https://github.com/osnotes/harbor/tree/20170617/src/common/models)

### Database
Harbor provides 2 scripts to create the tables which also shows the database models.
 
* [SQLite](https://github.com/osnotes/harbor/blob/20170617/make/common/db/registry_sqlite.sql)
* [MySQL](https://github.com/osnotes/harbor/blob/20170617/make/common/db/registry.sql).

### Database Migration

Harbor uses [Alembic](http://alembic.zzzcomputing.com/en/latest/) as the database migration tool. Code could be found [here](https://github.com/osnotes/harbor/tree/20170617/tools/migration).