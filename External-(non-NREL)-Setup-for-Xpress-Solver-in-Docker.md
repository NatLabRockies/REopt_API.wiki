To use the Xpress solver with the Docker container API setup, you must generate a license file (xpauth.xpr) for the `xpress_license_server` container using a _unique_ MAC address. This license must be a "Floating" type which is used for license _servers_, as it is used in this API.

In the docker-compose.yml file located in the top directory, replace the `mac_address` parameter of the `licenseserver` service with a randomly generated MAC address in the same format (use this [MAC address generator](https://www.macvendorlookup.com/mac-address-generator) with colon separator and lowercase letters).

Now perform step 2 of the [Docker setup](https://github.com/NREL/REopt_Lite_API/wiki/Installing-in-a-Docker-container) for Xpress (`docker compose build`). After that completes, run (replace **Your MAC Address** with the one you generated):

`docker run --entrypoint /bin/sh --name reopt_lite_api_licenseserver --mac-address` **Your MAC Address** `-itd reopt_lite_api_licenseserver`

Open a shell in the container by:
``` 
docker exec -it reopt_lite_api_licenseserver bash
```
Run the xphostid tool by:
```
xphostid
```

Copy the entire output under the `xphostid` command and save it into a text file and use that for generating the xpauth.xpr license (floating type) file.

Once you have generated the xpauth.xpr license file, put the file in the `julia_src/xpress/licenseserver` directory (overwrite the existing one, if there is one)

Start **again** from step 2 (performing step 2 again) and complete the remainder of the [Docker setup](https://github.com/NREL/REopt_Lite_API/wiki/Installing-in-a-Docker-container) for Xpress (`docker compose build`).