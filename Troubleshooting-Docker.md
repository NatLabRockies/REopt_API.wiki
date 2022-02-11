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

### Delete all docker images and build cache (**WARNING**: this will remove any images even if not associated with the REopt API)
```
docker system prune -a
```
### Remove selected images to avoid wiping non-REopt API images

First get a list of the images
```
docker images
```
Then do this for each of the REopt API images:
```
docker image rm [image_name]
```

### Check that everything is wiped
```
docker system df
```
You should see zeros across the board (unless you only removed selected images). There may be a dangling volume still, in which case you can:
```
docker volume prune
```

### Windows docker image build issue
Specifically for Windows operating machines, if you encounter an error which includes “bash^M”, run the following line of code in git bash terminal inside of your repository directory. You may need to repeat for each branch you work on... 
```
sed -i -e 's/\r$//' bin/wait-for-it.bash 
```
### Start the build process from [Docker setup](https://github.com/NREL/REopt_Lite_API/wiki/Installing-in-a-Docker-container)