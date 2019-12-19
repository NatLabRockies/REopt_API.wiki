This where we document the over-arching code structure.

[[images/reopt_api_structure.png]]


There are four different servers required for the API: 1. Django 2.
Celery 3. Redis 4. PostgreSQL

The Django server provides the API itself. The Celery server manages the
celery tasks (functions within the API). The Redis server is a database
for storing and retrieving Celery tasks (aka a message broker). The
PostgreSQL server is a database for all of the data models in the API
(stores inputs, outputs, and errors).

**SHOULD WE DELETE THIS FOR OS?**

When using the API locally a remote database can be used. However, due
to problems that can arise with database migrations (especially when
modifying inputs or outputs to the API) it is highly recommended that a
local database be used for development. Also, **a local PostgreSQL
database is necessary for running tests.**

**SHOULD WE DELETE THIS FOR OS?** In the production environment, we have
separate machines for the database components (Redis and PostgreSQL).
However, for development all of the servers are run locally.
