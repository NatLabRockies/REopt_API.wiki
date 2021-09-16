The REopt Lite API can be served locally for development via a [Docker container](https://github.com/NREL/REopt_Lite_API/wiki/Installing-in-a-Docker-container) or built piece-by-piece using the instructions below. Note that the Celery task manager package is not Windows compatible and thus these instructions only apply for Linux or Mac operating systems. (Windows users can use a Linux virtual machine or they can use the [Docker container](https://github.com/NREL/REopt_Lite_API/wiki/Installing-in-a-Docker-container) setup.)

There are separate instructions for [Mac](https://github.com/NREL/reopt_api/wiki/Installing-on-a-Mac-computer) and [Linux](https://github.com/NREL/reopt_api/wiki/Installing-in-Ubuntu-18.04-(and-Windows-via-VirtualBox)) developers. At high level the steps are:
1. Install and configure Python 3.6 with shared libraries enabled (for compatibility with PyJulia)
2. Clone the REopt API repository and install Python packages within a virtual environment
3. Set up user/environment specific variables
4. Choose a solver/optimizer (and install it if you have not already)
5. Install Julia and necessary packages (depends on solver)
6. Install and set up database dependencies
7. Test
