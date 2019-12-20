The REopt Lite API is built primarily in [Python 3.6](https://docs.python.org/3.6/), with the exception of the optimization kernel, which is written in Julia's [JuMP](http://www.juliaopt.org/JuMP.jl/v0.19.0/) modeling language. The API is served using the [Django 2.2 framework](https://docs.djangoproject.com/en/2.2/), with a [Postgres database backend](https://www.postgresql.org/docs/9.6/index.html). Task management is achieved with [Celery 4.3](https://docs.celeryproject.org/en/v4.3.0/). The figure below shows a how each of these pieces interact.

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
