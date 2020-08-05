After cloning the API, you must set up your keys.py.
Within the directory that you cloned the REopt API is a file called `keys.py.template`. First, copy `keys.py.template` to `keys.py` (in the same directory).
Then, [get a NREL Developer API key](https://developer.nrel.gov/signup/) and replace the `DEMO-KEY` value within `keys.py` with your API key.


Once you have your keys.py set up:
1. Install docker-compose
2. From the top directory:
```
docker-compose up
```
3. Make POST's and GET's using `0.0.0.0:8000/v1/` as the root URL.

Example POST (include json with Scenario input data in the Body): 0.0.0.0:8000/v1/job/?format=json&api_key=[copy your API key here]

Example GET: 0.0.0.0:8000/v1/job/[copy `run_uuid` from POST response here]/results/?api_key=[copy your API key here]

## Changing Solver
By default the solver is set to **Cbc** (because it does not require a license and therefore builds without any additional steps).
If you would like to use another solver we have set up Dockerfiles for SCIP and Xpress, but these (and other solvers) require extra steps, which are described below.

### SCIP
To use [SCIP](https://scip.zib.de/) you will need to download SCIPOptSuite-6.0.2-Linux.deb (or another version if you wish, but you will have to modify the Dockerfile.scip).
Place SCIPOptSuite-6.0.2-Linux.deb in the "solver" directory before running `docker-compose up`.
Note: if you have previously run `docker-compose up` with another solver then you will need to add the `--build` option.

Additionally, in docker-compose.yml, under the `celery` service, change the `dockerfile` setting to `Dockerfile.scip`
and change the `environment` variable for `SOLVER` within the `celery` and `reopt` services to `scip`.

Note: The Dockerfile.scip starts from the Ubuntu 18.04 image instead of the Python3 image because SCIP is not compatible for Jessie Debian 8 (which is the OS for the Python3 image).

### Xpress
First, obtain the install files from FICO Xpress and put the following files into the project "solver" directory:
- install.sh
- xp8.0.4_linux_x86_64.tar.gz
- xpauth.xpr (see "Xpress license" section below)

By default `docker-compose up` will use a file called `docker-compose.yml`. We have created another yml file for using xpress, which can be specified by running:
```
docker-compose -f docker-compose.xpress.yml up
```


### Xpress license
There is an extra step to get your Xpress license:
- After running `docker-compose -f docker-compose.xpress.yml up` you need to `docker exec -it celery bash` in order to run the Xpress Host ID tool.
- Once you are logged into a bash terminal within the celery container (via `docker exec -it celery bash`), change your directory via
```
cd /opt/xpressmp/bin/
```
- Then
```
./xphostid
```
- Copy the output of the Xpress Host ID tool and send to your Xpress license manager or use the online Xpress tool to get your `xpauth.xpr` file
- Finally, place your `xpauth.xpr` file in the `solver` directory and rebuild

NOTE: The license should be tied to the MAC address of the `celery` service image.
You can set the MAC address of the `celery` service in the docker-compose.yml file by changing the option:
```
mac_address: <image-mac-adress>
```
in the docker-compose.xpress.yml file.

You can check your MAC address by logging into the celery service with `docker exec -it celery /bin/bash` and then execute `mosel` to see something like:
```
Xpress licensing error 9: The license file only supports host ID(s) mx0242ac125004.
```
Then set your `mac_address` in the docker-compose.yml file to `02:42:ac:12:50:04` and run `docker-compose -f docker-compose.xpress.yml up` again.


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
