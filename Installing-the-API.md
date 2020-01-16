The REopt Lite API can be served locally for development via a [Docker container](https://github.com/NREL/reopt_api/blob/develop/docker-readme.md) or built piece-by-piece using the instructions below. Note that the Celery task manager package is not Windows compatible and thus these instructions only apply for Linux or Mac operating systems. (Windows users can use a Linux virtual machine.)

There are separate instructions for Mac and [Linux](https://github.com/NREL/reopt_api/wiki/Installing-in-Ubuntu-18.04-(and-Windows-via-VirtualBox)) developers. At high level the steps are:
1. Install and configure Python 3.6 with shared libraries enabled (for compatibility with PyJulia)
2. Clone the REopt API repository and install Python packages within a virtual environment
3. Set up user/environment specific variables
4. Choose a solver/optimizer (and install it if you have not already)
5. Install Julia and necessary packages (depends on solver)
6. Install and set up database dependencies


Step 1: Create Project Directory and Download Git Repo
------------------------------------------------------

We will refer to the root directory for installing everything as
**MY-API-FOLDER**, which can be anywhere you want, but make sure you have administrative-rights to this directory.

Open a terminal and:

    git clone https://github.com/nrel/reopt_api.git MY-API-FOLDER
    cd MY-API-FOLDER

You can check which branch you are on with `git status`. It should be
the develop branch.

Step 2: Declare Environment Variables
-------------------------------------

Next, you need to copy a couple of files to your \$HOME directory (which
has the alias of \~). Assuming that you do not already have a
`bash_profile` set up (otherwise you will want to copy and paste the
contents of the REopt API `.bash_profile` into your bash\_profile) from
MY-API-FOLDER:

    cp .bash_profile ~/.bash_profile
    cp .hscfg ~/.hscfg

> NOTE: If you are using zsh, replace ~/.bash_profile with ~/.zshenv

You then need to point the environment variables in the .bash\_profile
to the correct directories. Open the .bash\_profile file, which should look like this:

    #------------------------------------------------------------------------------
    #  Define the following based on your file structure
    #------------------------------------------------------------------------------
    #  xpress path 
    #  XPRESSDIR="/usr/local/opt/xpress"
    
    #  path to reopt_api/reo/src for SAM SDK C libraries
    SRC_DIR="~/projects/reopt/webtool/reopt_api/reo/src"

> NOTE: add Xpress path ONLY if you have an Xpress license, if not skip    adding it. Detailed instructions for setting up Xpress in [Step 7](#step-7-setting-up-xpress) below.

The `XPRESSDIR` is probably correct; but you will need to change the
`SRC_DIR`. Note that for these changes to take effect you need to either
`source` them or open a new terminal session.

Lastly, **using the template provided in the [MY-API-FOLDER](https://github.com/NREL/reopt_api/blob/develop/keys.py.template) add a *keys.py* file to the same folder** (these keys aren't version controlled and are unique for the individual developers to access NREL web services). You will need to obtain your unique developer key from here: https://developer.nrel.gov/docs/api-key/ and replace the DEMO_KEY in the *keys.py* file with that.

Step 3: Python 3.6.0 
------------------------------------------------------------------------
> NOTE: Any 3+ version should work but it has been tested with 3.6.0 and all other python and julia dependencies are working well with this version

In a terminal, you can check which version of python you have installed
with `python --version` If the response is: `Python 3.6.0` you can skip
Step 3

### MacOS

If you have not already, you need to install
[Xcode](https://developer.apple.com/xcode/), which can be found in the
app store or installed via terminal with `xcode-select --install`

We have found the cleanest way to install python 3.6.0 is using the pkg
file from python's
[website](https://www.python.org/ftp/python/3.6.0/python-3.6.0-macosx10.6.pkg).

> FYI: Mac computers come with python installed in two locations: 
 - `/System/Library/Frameworks/Python.framework` 
 - `/usr/bin/python`

These should not be modified since Apple and third party apps may depend on them. [Homebrew](http://docs.python-guide.org/en/latest/starting/install/osx/) is a popular option for managing Mac software packages, including python versions.

### Linux

Install python 3.6.0 from your distribution's package manager. Before installing Python 3.6.0, make sure that your Linux distribution has all of the required system packages to support Python 3.6.0. Research system needs based on your specific Linux distribution.

    sudo apt-get update
    sudo apt-get install python3.6

Step 4: Virtual Environment
---------------------------

Fortunately, there's an
[app](https://virtualenv.pypa.io/en/stable/userguide/) for that.

4.1  `pip3 install virtualenv`

4.2  `cd` to **MY-API-FOLDER** (if you are not there already)

4.3  `virtualenv --python=$(which python3) env`

> NOTE: Virtual environments can be installed into any directory with any name. However, we already have the "env" directory in the .gitignore file so that the virtual environment is not version controlled if it is installed in MY-API-FOLDER.

4.4  Activate the virtual environment, __which you should do whenever you
​    are using the API__:

    `source env/bin/activate`

> NOTE: If you open a new terminal or command prompt the environment will need to be activated for that session. Also, you can activate the environment from any directory by providing the full path to the `source` command.

> FYI: *_DO NOT DO THIS NOW_*, but for future reference, to deactivate the virtual environment, simply run `deactivate` from any directory.

Step 5: Install Requirements
----------------------------

`pip3 install -r requirements.txt`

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

TODO: Should be Postgres 9.6?

Postgres can be installed directly from their
[website](https://www.postgresql.org/download/), or through your package
manager. Once you've downloaded and installed PostgreSQL, you will want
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


### MacOS

    brew install postgres

Once Postgres is installed, you can enter the Postgres command shell
using `psql postgres`. From the Postgres shell you can execute the
following sql commands

    CREATE USER reopt WITH PASSWORD 'reopt';
    ALTER USER reopt CREATEDB;
    CREATE DATABASE reopt;
    GRANT ALL PRIVILEGES ON DATABASE reopt TO reopt;

### Linux

You can install all the Postgres tools we need by running the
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

Step 7: Setting up Xpress
-------------------------

In order to run the API, you'll need to get a license key for Xpress on
your virtual environment.

Please arrange for Xpress license if you wish to use this solver. Otherwise, an open-source solver (Cbc) option is provided. 

Step 8: Installing and Configuring Julia
-----------------------------------------
    NOTE: Any 1+ julia version should work but it has been tested with 1.1 and 1.2; all other python and julia dependencies are working well with these versions

-   Linux users: Either download from
    [https://julialang.org/downloads](https://julialang.org/downloads)
    or:

    wget https://julialang-s3.julialang.org/bin/linux/x64/1.2/julia-1.2.0-linux-x86_64.tar.gz

    tar xvzf julia-1.2.0-linux-x86_64.tar.gz

-   Mac users: Go to
    [https://julialang.org/downloads](https://julialang.org/downloads)

    -   download .dmg
    -   manually run
    -   click and drag icon to Applications

-   Add julia executable to the `PATH` `export PATH=$JULIA_PATH/bin:$PATH`

Step 9: JuMP and solver Installation
---------------------------------------

-   Open a terminal and launch julia with the command: `julia`
-   Install JuMP and other packages with the following commands:\
    `using Pkg`\
    `Pkg.add("Xpress")` - See note below\
    `Pkg.add("JuMP")`\
    `Pkg.add("Cbc")`\
    `Pkg.add("GLPK")`\
    `Pkg.add("MathOptInterface")`
> NOTE - only add Xpress.jl if you have xpress license on your machine.  


Step 10: Test the API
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