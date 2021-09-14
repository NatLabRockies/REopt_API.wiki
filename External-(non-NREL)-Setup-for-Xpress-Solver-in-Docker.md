To use the Xpress solver with the Docker container API setup, you must generate a license file (xpauth.xpr) for the xpress_license_server container using a unique MAC address. This license must be a "Floating" type which is used for license servers, as it is used in this API.

Before performing step 2 of the Docker setup, in the docker-compose.yml file located in the top directory, comment out the `mac_address` parameter of the `licenseserver` service by putting a `#` in front of it.

After performing step 2 of the Docker setup for Xpress (`docker compose build`), type:
```
docker run --entrypoint /bin/sh --name reopt_lite_api_licenseserver -itd reopt_lite_api_licenseserver
docker inspect reopt_lite_api_licenseserver
```
And write down the `MacAddress`.

Open a shell in the container by:
``` 
docker exec -it reopt_lite_api_licenseserver bash
```
Run the xphostid tool:
```
xphostid
```

Copy the entire output under the `xphostid` command into a text file and use that for generating the xpauth.xpr license (floating type).