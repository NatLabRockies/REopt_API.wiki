After cloning the API, you must set up your keys.py. **Please pull the latest code if you did not just clone the repository.**
Within the directory that you cloned the REopt API is a file called `keys.py.template`. First, make a copy of the `keys.py.template` file and rename it `keys.py` (in the same directory).
Then, [get a NREL Developer API key](https://developer.nrel.gov/signup/) and replace the `DEMO-KEY` value within `keys.py` with your API key.

If you intend to run `GHP` in your REopt evaluations, refer to [these GHP setup steps using git submodule](https://github.com/NREL/REopt_API/wiki/Setup-to-evaluate-GHP-locally).

Once you have your keys.py set up:
1. Install docker (https://www.docker.com/get-started) and create an account so that you are able to pull images from docker hub.
2. Build the docker images (only required the first time or if images changed since the last build - good practice to build if you've recently pulled the latest code). This step depends on what solver you plan on using. For external users without a commercial solver license `Cbc` is a free option (however, Cbc is relatively slow at solving mixed integer problems compared to commercial solvers). To use `Cbc`, from the top directory:
```
docker compose -f docker-compose.cbc.yml build
```
This will take some time to build (~10 minutes), and when it finishes you should see four images listed when you type `docker images` into a terminal or view the images in the Docker Desktop app.

Internal NREL developers should first follow [these instructions on NREL's private GitHub server](https://github.nrel.gov/REopt/API_scripts/wiki#to-decrypt-the-xpress-license-file) and right before doing the command below should temporarily get off the VPN. This is also for developers who have a commercial Xpress license who first follow [these instructions](https://github.com/NREL/REopt_Lite_API/wiki/External-%28non-NREL%29-Setup-for-Xpress-Solver-in-Docker):
```
docker compose build
```
without specifying the `Cbc` file.

3. Start the containers (anytime the containers are stopped or removed, or your computer sleeps/hibernates/restarts):
```
docker compose -f docker-compose.cbc.yml up
```
This should be pretty quick, but you have to wait for the containers to start running (Check Docker Desktop, another Docker UI, or type `docker ps` into another terminal to see a list of five running containers).

Internal NREL developers or developers who have [setup with Xpress](https://github.com/NREL/REopt_Lite_API/wiki/External-%28non-NREL%29-Setup-for-Xpress-Solver-in-Docker) can use:
```
docker compose up
```
without specifying the Cbc file.

4. Make POST's and GET's using `0.0.0.0:8000/v1/` (or replace `0.0.0.0` with `localhost` for Windows users) as the root URL.

Example POST (include json with Scenario input data in the Body): 0.0.0.0:8000/v1/job/?format=json&api_key=[copy your API key here]

Example GET: 0.0.0.0:8000/v1/job/[copy `run_uuid` from POST response here]/results/?api_key=[copy your API key here]

### Interactive Commands on Container
To check if all the containers are running as expected, run the following command:
```
docker ps
```
You can interactively run commands in a docker container with:

```
docker exec -it <container-name> /bin/bash
```
where container names can be found via `docker ps`. For more see the [Docker documentation](https://docs.docker.com/).

For instructions on running tests when logged into the `celery` container see [Testing the REopt API](https://github.com/NREL/reopt_api/wiki/Testing-the-REopt-API).

5. Stop/Remove the containers. Docker containers are meant to be ephemeral, only persisting for the required development and testing. When you are finished with them, it is good practice to stop and remove them. The command below stops and removes containers, and removes the database which is stored in a docker volume (-v).
``` 
docker compose -f docker-compose.cbc.yml down -v
```

The next time you want to run the app, start at step 2 (`build`) if the images have changes or were removed or step 3 (`up`) if not.

### FAQ

#### Out-of-memory issues
If you installed docker-compose via Docker Desktop the default memory limits for the `celery` container maybe too low (2GB for Mac for example). The optimization process can take more than 3 GB of memory, which will lead to a container killing the process. Therefore, we recommend increasing the Docker memory limit to at least 4 GB.

#### Address already in use
If you are already running PostgreSQL or Redis when you start the docker containers then you may get a conflict with the ports that PostgreSQL and Redis use. To fix this you can either shut down your PostgreSQL and/or Redis servers or change the port numbers in the docker-compose.yml file. For more on ports see the [Docker documentation](https://docs.docker.com/).

## Developing the REopt Julia package locally in concert with the API
Instead of using the default `docker-compose.yml` file when developing the Julia package locally in concert with the API one must use the `docker-compose.nojul.yml` file for starting the the API components (Redis, Postgresql, Django, Celery, and a solver license server if you have one). As the name implies, the `docker-compose.nojul.yml` does not start a Julia service. Instead, to test the API with local changes to the Julia package one must start the Julia HTTP service locally in an environment that points towards your local copy of the Julia package.

### Step-by-step process
1. Make your changes to the Julia package and/or the API code as needed.
2. `docker-compose -f docker-compose.nojul.yml up` (This step can really be run at any time, unless you are modifying Celery tasks such as `run_jump_model`, which requires restarting the Django and Celery services to pick up on changes.)
3. Point the julia_src environment to your local copy of the Julia package by running the following **from the `julia_src` directory**:
```
julia --project=.
using Pkg
Pkg.develop("REoptLite")
```
4. Exit the Julia session from the previous step and run `julia --project=. http.jl`. This will start the Julia HTTP server that will provide the `reopt` endpoint, which will use your local copy of the REoptLite Julia package to `run_reopt`.

NOTES:
- Step 3 will modify the `julia_src/Manifest.toml` file for the REoptLite entry. DO NOT COMMIT THESE CHANGES. Once you are done testing your local changes to the Julia package, reset the `julia_src` environment with:
```
julia --project=julia_src
using Pkg
Pkg.free("REoptLite")
```
