To use the Xpress solver with the Docker container API setup, you must generate a license file (xpauth.xpr) for the xpress_license_server container using a unique MAC address.

Before performing step 2 of the Docker setup, in the docker-compose.yml file in the top directory, comment out the `mac_address` parameter of the `licenseserver` service but putting a `#` in front of it.

After performing step 2 of the Docker setup for Xpress (`docker compose build`), type:
```
docker run --entrypoint /bin/sh --name reopt_lite_api_licenseserver -itd reopt_lite_api_licenseserver
```

**In-progress (not finished!)...**