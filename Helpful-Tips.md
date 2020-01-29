PostgreSQL Tips
===============

Creating new inputs to the API and working with Django migrations can be
confusing at first. If you totally bugger up your local PostgreSQL database
during development, log into psql and:

(**WARNING** the following steps will wipe your reopt database!)

    drop database reopt;
    create database reopt;

Then in your development environment:

    python manage.py migrate

Working with PostgreSQL can be tricky. Here are a few good resources:
[link1](https://www.codementor.io/engineerapart/getting-started-with-postgresql-on-mac-osx-are8jcopb)
[link2](https://www.a2hosting.com/kb/developer-corner/postgresql/managing-postgresql-databases-and-users-from-the-command-line)
