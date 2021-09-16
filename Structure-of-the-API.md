The REopt Lite API is built primarily in [Python 3.6](https://docs.python.org/3.6/), with the exception of the optimization kernel, which is written in Julia's [JuMP](http://www.juliaopt.org/JuMP.jl/v0.19.0/) modeling language. The API is served using the [Django 2.2 framework](https://docs.djangoproject.com/en/2.2/), with a [PostgreSQL database backend](https://www.postgresql.org/docs/9.6/index.html). Task management is achieved with [Celery 4.3](https://docs.celeryproject.org/en/v4.3.0/), which uses [Redis](https://redis.io/) as a message broker. The figure below shows a how each of these pieces interact.

[[images/reopt_api_structure.png]]

In brief, 
- the Django server provides the API itself, 
- the Celery server manages the tasks (functions within the API)
- the Redis server is a database for storing and retrieving Celery tasks (aka a message broker),
- and the PostgreSQL server is a database for all of the data models in the API (stores inputs, outputs, and errors).

## Workflow for REopt Lite jobs
The REopt Lite API has many endpoints. The endpoint for optimizing an energy system is described here. 

The steps behind an optimization are:
1. A POST is made at `<host-url>/v1/job` (for a description of all input parameters GET `<host-url>/v1/help`)
2. `reo/api.py` validates the POST, sets up the four celery tasks, and returns a `run_uuid`
3. `reo/scenario.py` sets up all the inputs for the two optimization tasks
4. Two `reo/src/run_jump_model.py` tasks are run in parallel, one for the business-as-usual costs, and one for the minimum life cycle cost system
5. `reo/process_results.py` processes the outputs from the two REopt tasks and saves them to database.

## API Versioning
Currently there is only one version, v1, of the API. However, v2 of the API is in progress and affects the overall structure of the API as described above. Simply put, for v2 all of the Julia code (except the internal Julia API) will be housed in a separate Julia package. This will allow one to develop and use REopt entirely in one language (and without all the API dependencies such as a back end database and task queue). Also, the number of celery tasks for each job goes from four in v1 to only one in v2. More to come on v2 soon!

## Other API endpoints
Please see the documentation at [developer.nrel.gov](https://developer.nrel.gov/docs/energy-optimization/reopt-v1/) for more on the API and how to use it.