If you are having trouble getting the API setup with Docker after you've attempted it the first time, it is suggested to start from scratch with the images and containers:

### Stop and remove all docker containers and volumes
For Cbc solver:
```
docker compose -f docker-compose.cbc.yml down -v
```

For Xpress solver:
```
docker compose down -v
```

### Delete all docker images and build cache
```
docker system prune -a
```

### Start the build process from [Docker setup](https://github.com/NREL/REopt_Lite_API/wiki/Installing-in-a-Docker-container)