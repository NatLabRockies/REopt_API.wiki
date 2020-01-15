# Install instructions for Windows and Linux developers
These are the recommended instructions for those developing the API on a Windows or Linux operating system. Windows users will have to start from a [VirtualBox](https://www.virtualbox.org/) and install [Ubuntu 18.04 as the operating system](https://linuxhint.com/install_ubuntu_18-04_virtualbox/).

## Cloning the REopt API code
We will refer to the root directory for installing everything as **MY-API-FOLDER**, which can be anywhere you want.

Open a terminal and:
```
sudo apt update
sudo apt install -y git python3-pip python3-venv postgresql
git clone https://github.com/nrel/reopt_api.git MY-API-FOLDER
cd MY-API-FOLDER
python3 -m venv env
source env/bin/activate
pip3 install -r requirements.txt
```
You can check which branch you are on with `git status`. It should be
the develop branch.

## Setting up user defined parameters
Within MY-API-FOLDER is a file called `keys.py.template`. First, copy `keys.py.template` to `keys.py` (in the same directory. Then, [get a NREL Developer API key](https://developer.nrel.gov/signup/) and replace the `DEMO-KEY` value within `keys.py` with your API key.

## Python dependencies
Ubuntu 18.04 comes with Python 3.6 installed. It is run via `python3`.

## Julia dependencies
There are many ways to install Julia. The REopt API has been tested with Julia 1.2. Downloads are available [here](https://julialang.org/downloads/).

## Database dependencies
With PostgreSQL installed in the prior steps, one can log into it and set up the REopt API database as follows:
```
sudo su - postgres
psql postgres
CREATE USER reopt WITH PASSWORD 'reopt';
ALTER USER reopt CREATEDB;
CREATE DATABASE reopt;
GRANT ALL PRIVILEGES ON DATABASE reopt TO reopt;
\q
exit
```
