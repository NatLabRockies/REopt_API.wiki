After cloning the API, you must set up your keys.py. **Please pull the latest code if you did not just clone the repository.**
Within the directory that you cloned the REopt API is a file called `keys.py.template`. First, make a copy of the `keys.py.template` file and rename it `keys.py` (in the same directory).
Then, [get a NREL Developer API key](https://developer.nrel.gov/signup/) and replace the `DEMO-KEY` value within `keys.py` with your API key.


Once you have your keys.py set up:
1. Install docker (https://www.docker.com/get-started) and create an account so that you are able to pull images from docker hub.
2. Build the docker images (first time or if changed). This step depends on what solver you plan on using. For external users without a commercial solver license `Cbc` is a free option (however, Cbc is relatively slow at solving mixed integer problems compared to commercial solvers). To use `Cbc`, from the top directory:
```
docker compose -f docker-compose.cbc.yml build
```
This may take some time to build (~10 minutes), and when it finishes you should see all the containers running (Check Docker Desktop, another Docker UI, or type `docker ps` into another terminal to see a list of running containers). If not, see docker image build troubleshooting.

Internal NREL developers can use `docker compose up` without specifying the `Cbc` file. Detailed instructions [on NREL's private GitHub server](https://github.nrel.gov/REopt/API_scripts/wiki#to-decrypt-the-xpress-license-file).

3. Make POST's and GET's using `0.0.0.0:8000/v1/` (or replace `0.0.0.0` with `localhost` for Windows users) as the root URL.

Example POST (include json with Scenario input data in the Body): 0.0.0.0:8000/v1/job/?format=json&api_key=[copy your API key here]

Example GET: 0.0.0.0:8000/v1/job/[copy `run_uuid` from POST response here]/results/?api_key=[copy your API key here]

### Interactive Commands on Container
#### to check if all the containers are running as expected, run the following command:
```
docker ps
```
You can interactively run commands in a docker container with:

```
docker exec -it <container-name> /bin/bash
```
where container names can be found via `docker ps`. For more see the [Docker documentation](https://docs.docker.com/).

For instructions on running tests when logged into the `celery` container see [Testing the REopt API](https://github.com/NREL/reopt_api/wiki/Testing-the-REopt-API).


### FAQ

#### Out-of-memory issues
If you installed docker-compose via Docker Desktop the default memory limits for the `celery` container maybe too low (2GB for Mac for example). The optimization process can take more than 3 GB of memory, which will lead to a container killing the process. Therefore, we recommend increasing the Docker memory limit to at least 4 GB.

#### Address already in use
If you are already running PostgreSQL or Redis when you start the docker containers then you may get a conflict with the ports that PostgreSQL and Redis use. To fix this you can either shut down your PostgreSQL and/or Redis servers or change the port numbers in the docker-compose.yml file. For more on ports see the [Docker documentation](https://docs.docker.com/).
