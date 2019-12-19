# Install the plugin
-   Open pycharm
-   Go to `File -> Settings -> Plugins -> Browse Repositories`
-   Search `Julia`
-   install the Julia plugin and restart Pycharm

## Set up julia project environment inside reopt\_api folder

-   Open a new terminal

-   Navigate to `$REOPT_PATH/reo_jump`

-   Open `julia-optimization` in a text editor

-   Replace the paths to reflect your paths for `$JULIA_PATH` and
    `REOPT_PATH`:
    `$JULIA_PATH/bin/julia --project="$REOPT_PATH/reo_jump/env" $@`

-   Navigate to `$REOPT_PATH/reo_jump/env`, type: `julia` to activate
    the Julia REPL

-   Type `]` to toggle to the `Pkg` specific REPL, see more
    [here](https://docs.julialang.org/en/v1/stdlib/Pkg/index.html)

-   You will see **(v1.0)\>** in the repl:

-   ![snapshot of Julia REPL](julia_REPL.png)\

-   type the following commands:

    **(v1.0)**\> `activate .` *this command will activate an environment
    within the current folder, `env`*

-   You will see **(v1.0)\>** changing to **(env)\>** in the repl.
    You've setup the environment, and now will define packages for that
    environment:

    **(env)**\> `status`\
    **(env)**\> `add Cbc`\
    **(env)**\> `add GLPK`\
    **(env)**\> `add MathOptInterface`\
    **(env)**\> `add Interact`\
    **(env)**\> `add PowerSystems#dev`

## Setting up project interpreter for running Julia file inside PyCharm

-   go to `File->Settings->Languages & Frameworks->Julia`

-   ![snapshot of Julia
    Interpreter](Pycharm_Julia_Interpreter_setting.png)\

-   Enter the paths in the *Julia executable* and *Julia base path* as
    shown the above snapshot

-   Hit *Apply* and *OK*

-   Click on the drop-down toward the right (up) of the PyCharm main
    screen (shown in the following image):\

-   ![getting to *Edit Configuration* window](edit_config_1.png)\

-   Click on \_Edit Configurations and hit on + button.

-   Pick *Julia* in the options which show up when you click + button

-   fill out the details as given in the following snapshot:\

-   ![Pycharm Interpreter for Julia](edit_config_2.png)\

-   **ed\_example.jl** file is an example julia script located inside
    reo\_jump folder

-   **julia-optimization** was created in previous steps

-   Hit *Apply* and *OK*

## Setting up python project interpreter in PyCharm

-   go to `File->Settings->Project->Project Interpreter`
-   Add existing project interpreter, point to
    `$MINICONDA_PATH/envs/reo_jump/bin/python`
-   Hit *Apply* and *OK*