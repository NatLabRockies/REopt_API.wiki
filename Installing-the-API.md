The REopt Lite API can be served locally for development via a [Docker container](github.com/NREL/reopt_docker) or built piece-by-piece using the instructions below. Note that the Celery task manager package is not Windows compatible and thus these instructions only apply for Linux or Mac operating systems. (Windows users can use a Linux virtual machine.)


Step 1: Create Project Directory and Download Git Repo
------------------------------------------------------

We will refer to the root directory for installing everything as
**MY-API-FOLDER**, which can be anywhere you want.

Open a terminal and:

    git clone https://github.com/nrel/reopt_api.git MY-API-FOLDER
    cd MY-API-FOLDER

You can check which branch you are on with `git status`. It should be
the develop branch.

Step 2: Declare Environment Variables
-------------------------------------

Next, you need to copy a couple files to your \$HOME directory (which
has the alias of \~). Assuming that you do not already have a
`bash_profile` set up (otherwise you will want to copy and paste the
contents of the REopt API `.bash_profile` into your bash\_profile) from
MY-API-FOLDER:

    cp .bash_profile ~/.bash_profile
    cp .hscfg ~/.hscfg

You then need to point the environment variables in the .bash\_profile
to the correct directories:

    #------------------------------------------------------------------------------
    #  Define the following based on your file structure
    #------------------------------------------------------------------------------
    #  xpress path (ONLY if you have an Xpress license, if not skip adding this path)
    XPRESSDIR="/usr/local/opt/xpress"

    #  path to reopt_api/reo/src for SAM SDK C libraries
    SRC_DIR="~/projects/reopt/webtool/reopt_api/reo/src"

The `XPRESSDIR` is probably correct; but you will need to change the
`SRC_DIR`. Note that for these changes to take effect you need to either
`source` them or open a new terminal session.

Lastly, **using the template provided in the [MY-API-FOLDER](https://github.com/NREL/reopt_api/blob/develop/keys.py.template) add a *keys.py* file to the same folder** (these keys aren't version controlled and are unique for the individual developers to access NREL web services).

Step 3: Python 3.6.0 
------------------------------------------------------------------------
    NOTE: Any 3+ version should work but it has been tested with 3.6.0 and all other python and julia dependencies are working well with this version

In a terminal, you can check which version of python you have installed
with `python --version` If the response is: `Python 3.6.0` you can skip
to Step 3

### MacOS

If you have not already, you need to install
[Xcode](https://developer.apple.com/xcode/), which can be found in the
app store or installed via terminal with `xcode-select --install`

We have found the cleanest way to install python 3.6.0 is using the pkg
file from python's
[website](https://www.python.org/ftp/python/3.6.0/python-3.6.0-macosx10.6.pkg).

#### FYI

Mac computers come with python installed in two locations:
`/System/Library/Frameworks/Python.framework` and `/usr/bin/python`.
These should not be modified since Apple and third party apps may depend
on them.
[Homebrew](http://docs.python-guide.org/en/latest/starting/install/osx/)
is a popular option for managing Mac software packages, including python
versions.

### Linux

Install python 3.6.0 from your distribution's package manager.

    sudo apt-get update
    sudo apt-get install python3.6

Step 4: Virtual Environment
---------------------------

Fortunately, there's an
[app](https://virtualenv.pypa.io/en/stable/userguide/) for that.

1.  `pip3 install virtualenv`

2.  `cd` to **MY-API-FOLDER** (if you are not there already)

3.  `virtualenv --python=$(which python3) env`

    NOTE: Virtual environments can be installed into any directory with
    any name. However, we already have the "env" directory in the
    .gitignore file so that the virtual environment is not version
    controlled if it is installed in MY-API-FOLDER.

4.  Activate the virtual environment, which you should do whenever you
    are using the API:

    -   `source env/bin/activate`
    -   NOTE: If you open a new terminal or command prompt the
        environment will need to be activated for that session. Also,
        you can activate the environment from any directory by providing
        the full path to the `source` command.

#### FYI

DO NOT DO THIS NOW, but for future reference, to deactivate the virtual environment,
simply `deactivate` from any directory.

Step 5: Install Requirements
----------------------------

`pip install -r requirements.txt`

Step 6: Set up database servers
-------------------------------

Note that all of the commands below are done in MY-API-FOLDER with the
virtual environment activated.

### Redis server

To install redis go [here](https://redis.io/topics/quickstart) or Mac
users can install it with homebrew `brew install redis`

Start the server with:

    redis-server

### PostgreSQL backend database

Postgre can be installed directly from their
[website](https://www.postgresql.org/download/), or through your package
manager.Once you've downloaded and installed PostgreSQL, you will want
to setup a local database. By default, when PostgreSQL is installed, it
automatically creates a database user called **postgres**. Using the
postgres user you will create a local database called "reopt", with a
username "reopt", and password "reopt":

Once it is installed you will need to create a database and user. The
database name, user name and password are all "reopt"

Working with PostgreSQL can be tricky. Here are a few good resources:
[link1](https://www.codementor.io/engineerapart/getting-started-with-postgresql-on-mac-osx-are8jcopb)
[link2](https://www.a2hosting.com/kb/developer-corner/postgresql/managing-postgresql-databases-and-users-from-the-command-line)

Once your PostgreSQL server is up and running, in your development
environment:

    python manage.py migrate


MacOS
=====

    brew install postgres

Once Postgre is installed, you can enter the Postgres command shell
using `psql postgres`. From the Postgres shell you can execture the
following sql commands

    CREATE USER reopt WITH PASSWORD 'reopt';
    ALTER USER reopt CREATEDB;
    CREATE DATABASE reopt;
    GRANT ALL PRIVILEGES ON DATABASE reopt TO reopt;

Linux
=====

You can install all the Postgre tools we need by running the
following commands in your terminal:

    sudo apt-get update
    sudo apt-get install postgresql postgresql-contrib postgresql-client-common
    postgresql-client

    sudo su - postgres
    psql postgres
    CREATE USER reopt WITH PASSWORD 'reopt';
    ALTER USER reopt CREATEDB;
    CREATE DATABASE reopt;
    GRANT ALL PRIVILEGES ON DATABASE reopt TO reopt;


#### FYI

If you totally bugger up your local PostgreSQL database during
development, log into psql and:

    drop database reopt;
    create database reopt;

Then in your development environment:

    python manage.py migrate

Step 6: Setting up Xpress
-------------------------

In order to run the API, you'll need to get a license key for Xpress on
your virtual environment. 
For NREL internal developers: To do this, please follow the instructions
here: https://github.nrel.gov/dcutler/fico-xpress. If you don't have
access to this page, email Dylan Cutler.
For external developers: Please arrange for Xpress license if you wish to use this solver. Otherwise, an open-source solver (Cbc) option is provided. 

Step 7 Installing and Configuring Julia
---------------------------------------


-   Linux users: Either download from
    `<a href="https://julialang.org/downloads" target="blank">`{=html}here`</a>`{=html}
    or:

    `wget https://julialang-s3.julialang.org/bin/linux/x64/1.0/julia-1.1.1-linux-x86_64.tar.gz`

    `tar xvzf julia-1.1.1-linux-x86_64.tar.gz`

-   Mac users: Go to
    `<a href="https://julialang.org/downloads" target="blank">`{=html}here`</a>`{=html}

    -   download .dmg
    -   manually run
    -   click and drag icon to Applications

-   Add julia executable to the `PATH` `export PATH=$JULIA_PATH/bin:$PATH`

-   Julia configuration setup. When setting up julia, by default a
    `.julia` folder is created in `$HOME`: `cd $HOME/.julia/`
    `mkdir config`

-   Create a file named startup.jl in the newly created folder (you will
    need a text editor like gedit to create a file)


### Step 3: IJulia and JuMP Installation

-   Open a terminal and launch julia with the command: `julia`
-   Install IJulia with the following commands:\
    `using Pkg`\
    `Pkg.add("IJulia")`\
    `Pkg.add("JuMP")`\
-   Further help on IJulia notebook:
    [here](https://github.com/JuliaLang/IJulia.jl)
    NOTE: IJulia installation is _optional_. For working with reopt_api, you will not need to use IJulia.

### Step 4 Installing Solvers

-   Execute the following set of commands:\
    `Pkg.add("Cbc")`\
    `Pkg.add("GLPK")`\
    `Pkg.add("MathOptInterface")`

#### Step 4.1 Additional dependencies to install (outside of Julia environment)

-   for linux users: `sudo apt-get update`\
    `sudo apt-get install gfortran`

-   for mac users: `conda install -c anaconda gfortran_osx-64`


Step 7: Test the API
--------------------

Run all test with `python manage.py test`. When tests are run, a new
PostgreSQL database will be created, with `test_` prepended to the
`NAME` defined in dev\_settings.py.

#### FYI

A good option to know is `--failfast`, as in:

    python manage.py test --failfast

which will stop the test suite as soon as one test fails or errors.

You can also test individual apps:

    python manage.py test reo.tests

Or an individual test function:

    python manage.py test reo.tests.test_wind