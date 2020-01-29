Install instructions for Windows and Linux developers
=====================================================

These are the recommended instructions for those developing the API on a Windows
or Linux operating system. Windows users will have to start from a
[VirtualBox](https://www.virtualbox.org/) and install [Ubuntu 18.04 as the
operating system](https://linuxhint.com/install_ubuntu_18-04_virtualbox/). Note
that the REopt API has been tested with Python 3.6 and may not work with other
versions.

At high level the steps are: 1. Install and configure Python 3.6 with shared
libraries enabled (for compatibility with PyJulia) 2. Clone the REopt API
repository and install Python packages within a virtual environment 3. Set up
user/environment specific variables 4. Choose a solver/optimizer (and install it
if you have not already) 5. Install Julia and necessary packages (depends on
solver) 6. Install and set up database dependencies 7. Test

1. Python dependencies
----------------------

Ubuntu 18.04 comes with Python 3.6 installed. However, in order to use PyJulia
[we must configure Python with `--enable-shared`
option](https://pyjulia.readthedocs.io/en/latest/troubleshooting.html). You can
download the Python 3.6 source file from
[here](https://www.python.org/downloads/source).

For this example, we will assume that you have placed the unzipped files that
you downloaded from the previous link in `/usr/lib/Python-3.6.10`. There is one
[bug](https://bugs.python.org/issue36135) we must address before configuring the
Python installation: first, add the the text
`deb-src http://archive.ubuntu.com/ubuntu/ bionic main` to the end of
`/etc/apt/sources.list`:

    sudo vi /etc/apt/sources.list

1.  Press "shift+GG" (to go to end of file)
2.  Press "o" to insert line
3.  Type in `deb-src http://archive.ubuntu.com/ubuntu/ bionic main`
4.  Press Escape
5.  Type ":wq" and hit enter

Then

    sudo apt update
    sudo apt-get build-dep python3.6

From the `/usr/lib/Python-3.6.10` directory run:

    ./configure --enable-shared
    make
    sudo make altinstall

This should add the version of Python that you downloaded to the `python3.6`
executable. Check with

    python3.6 --version

2. Cloning the REopt API code and installing Python packages
------------------------------------------------------------

We will refer to the root directory for installing everything as
**MY-API-FOLDER**, which can be anywhere you want. Note that if you exclude
MY-API-FOLDER from the end of the `git clone` command then the repo will be
cloned into a folder named "repot\_api" by default.

Open a terminal and:

    sudo apt update
    sudo apt install -y git python3-pip python3-venv postgresql redis-server
    git clone https://github.com/nrel/reopt_api.git MY-API-FOLDER
    cd MY-API-FOLDER
    python3.6 -m venv env
    source env/bin/activate
    pip3 install -r requirements.txt

You can check which branch you are on with `git status`. It should be the
develop branch.

(Note that you can deactivate the virtual environment with the `deactivate`
command - but don't do that now!)

3. Setting up user defined parameters
-------------------------------------

### keys.py

Within MY-API-FOLDER is a file called `keys.py.template`. First, copy
`keys.py.template` to `keys.py` (in the same directory. Then, [get a NREL
Developer API key](https://developer.nrel.gov/signup/) and replace the
`DEMO-KEY` value within `keys.py` with your API key.

### .bash\_profile

A template for a `.bash_profile` has been provided for users. The
`.bash_profile` sets environment variables that the REopt API relies on. If you
have not already defined your own `.bash_profile` then you can simply:

    cp path/to/MY-API-FOLDER/.bash_profile ~

which will copy the provided `.bash_profile` to your `$HOME` directory. **Note
that the bash terminal must be reloaded for the new environment variables to be
sourced from the `~/.bash_profile`**, which can be done via
`source ~/.bash_profile` within any session. Or, to have the `~/.bash_profile`
sourced with every terminal start-up you can change your terminal preferences to
"Run command as login shell".

**You must change the `SRC_DIR` variable if you have not cloned the Git
repository to `${HOME}/reopt_api/reo/src`**.

Also note that environment variables for using the FICO Xpress solver are
defined in the `.bash_profile`, and you must update the `XPRESS_DIR` if you do
not install the Xpress solver to `/usr/local/opt/xpress`. If you are not using
Xpress then you can leave the Xpress path variables commented out.

### .hscfg

To use the WindToolKit API you must copy the provided configuration file to your
home directory:

    cp .hscfg ~/.hscfg

**TODO: is the API key in .hscfg okay to share with public?**

4. Solver dependencies
----------------------

The REopt API has a mixed-integer linear program (MILP) at its core, which
relies on a MILP solver to determine the optimal solution to each scenario. Many
REopt problems are very complex and therefore open-source solvers can take many
hours to find solutions. The REopt API was developed using a commercial solver
(FICO Xpress) but open-source solver options have been verified to work with the
REopt API as well. Solver options include: - Xpress (commercial and academic
licenses) - CBC (no license required) - SCIP (free license) - Gurobi (commercial
and academic licenses) - CPLEX (commercial and academic licenses)

The important thing to note here is that the solver you choose also impacts the
Julia package that you need to install: each solver has a corresponding Julia
package. For example, the Xpress solver relies on
[Xpress.jl](https://github.com/JuliaOpt/Xpress.jl) to act as an interface
between Julia and Xpress.

5. Julia dependencies
---------------------

There are many ways to install Julia. The REopt API has been tested with Julia
1.2 and 1.3. Downloads are available [here](https://julialang.org/downloads/).

There are also many ways to add Julia to your system `$PATH`. One way is to add
it in your `~/.bash_profile`, for example:

    PATH="/usr/lib/julia-1.2.0/bin:${PATH}"
    export PATH

Once Julia is installed you will need to download the necessary packages. We
currently support Cbc, SCIP and Xpress solvers, and each of them have their own
julia environment. From MY-API-FOLDER with the *Python virtual environment
activated*, run the following command to install all the packages to use the api
with the Cbc solver:

    julia --project="./julia_envs/Cbc"
    > ]
    pkg> instantiate
    pkg> (backspace to exit pkg manager)
    > exit()

If you would like to use SCIP or Xpress, just change the project path to the
corresponding subdirectory (i.e. `julia --project="./julia_envs/Xpress"`) and
run the other commands in order.

> If you are using a solver other than Cbc you will also need to change the
> `SOLVER` environment variable to `xpress` or `scip` using the following
> command
>
>     export SOLVER=xpress
>
> you will likely want to change the line `export SOLVER=Cbc` to the solver you
> intend to use in the .bash\_profile you are using.

> If would like use an unsupported solver, you can create a new environment with
> the same packages in the `Project.toml` of the Cbc environment (excluding
> Cbc.jl) along with the julia package for your solver. You can also open an
> issue and we can work with you to get your desired solver working.

Now that Julia and PyCall are installed, we can connect the Python and Julia
executables using the `julia` package in Python. This next step must be executed
with your Python virtual environment activated so that the correct Python
executable gets linked to julia:

    python3
    > import julia
    > julia.install()
    > exit()

6. Database dependencies
------------------------

With PostgreSQL installed in the prior steps, one can log into it and set up the
REopt API database as follows:

    sudo su - postgres
    psql postgres
    CREATE USER reopt WITH PASSWORD 'reopt';
    ALTER USER reopt CREATEDB;
    CREATE DATABASE reopt;
    GRANT ALL PRIVILEGES ON DATABASE reopt TO reopt;
    \q
    exit

Now that the REopt API database is set up, we can migrate all the tables using
Django's manage.py function. From MY-API-FOLDER with the virtual environment
activated, run:

    python3 manage.py migrate

which will set up all the tables in the `reopt` database for the API.

We have also already installed the `redis-server` in the first step. It should
already be running, but you can check by simply executing `redis-server`.

7. Test your API installation
-----------------------------

See the [Wiki page on
testing](https://github.com/NREL/reopt_api/wiki/Testing-the-REopt-API) for how
to test the API. If you are using an open-source solver then it is recommended
that you only run some select tests. With a commercial solver all tests can
complete in approximately 20-30 minutes - but open source solvers will take
several hours or more.

You can also test your API directly with your own POST's. To do so you will need
to start all the necessary servers. In separate terminal windows you need to
run: - `python manage.py runserver` - `redis-server` -
`celery -A reopt_api worker --loglevel=info` For more on all of these pieces see
[Structure of the
API](https://github.com/NREL/reopt_api/wiki/Structure-of-the-API).
