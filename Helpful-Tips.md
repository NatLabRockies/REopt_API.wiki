# PostgreSQL Tips
Creating new inputs to the API and working with Django migrations can be confusing at first. If you totally bugger up your local PostgreSQL database during development, log into psql and:

(**WARNING** the following steps will wipe your reopt database!)
```
drop database reopt;
create database reopt;
```
Then in your development environment:
```
python manage.py migrate
```
If you are using Docker containers, the easiest way to wipe the database is:

For Cbc solver:
```
docker compose -f docker-compose.cbc.yml down -v
```
For Xpress solver:
```
docker compose down -v
```
This removes all API containers and deletes the volume (`-v`) that stores the PostgreSQL database. The database will be recreated when you:

For Cbc solver:
```
docker compose -f docker-compose.cbc.yml up
```
For Xpress solver:
```
docker compose up
``` 

Working with PostgreSQL can be tricky. Here are a few good resources:
[link1](https://www.codementor.io/engineerapart/getting-started-with-postgresql-on-mac-osx-are8jcopb)
[link2](https://www.a2hosting.com/kb/developer-corner/postgresql/managing-postgresql-databases-and-users-from-the-command-line)
