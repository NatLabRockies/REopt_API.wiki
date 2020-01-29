If you just want to use the REopt Lite API (and not modify the code or host the
API on your own server) then you can access our production version of the API
via the [NREL Developer
Network](https://developer.nrel.gov/docs/energy-optimization/reopt-v1/).

This guide for modifying the code to build additional functionalities you
desire. Please take a look at the [The structure of the
API](https://github.com/NREL/reopt_api/wiki) to get an overview of the full
software stack before getting started with code-modifications. Also, you will
need to have the code downloaded and development environment set-up on your
machine to be able to make modifications. For installation instructions refer to
[Installing the API](https://github.com/NREL/reopt_api/wiki/Installing-the-API)
guide.

At last, if you would like your modifications (bug-fixes or new features) to be
included in the tool, please refer to the [Contributing to REopt
Lite](https://github.com/NREL/reopt_api/blob/develop/CONTRIBUTING.md) document.

In this guide, a feature development process is described. Firstly, in a
succinct [step-by-step](#step-by-step-process-for-new-feature-development)
format and then a [detailed process](#example-driven-process-explanation) is
presented with an example model where the following questions are answered:

1.  [How to define a new model?](#defining-the-model)

2.  [Where will the new model
    reside](#finding-the-module-in-which-model-will-reside)?

3.  [How does the version-control thing work](#git-work-flow)?

4.  [How to test if the intended functionality is working within the
    model](#creating-new-test)?

5.  [How to *actually* code a new feature](#coding-the-new-feature)?!

6.  [How do I know if the feature is working as intended](#test-and-test-again)?

> **NOTE**: Following the suggestions provided in [Development
> Guidelines](#development-guidelines) section will help your development
> process get streamlined and effective.

Step-by-step process for new feature development
------------------------------------------------

> **NOTE**: always remember to activate the virtual environment before working
> on the REopt Lite code! See [Installing the
> API](https://github.com/NREL/reopt_api/wiki/Installing-the-API) document for
> the process of activating the virtual environment.

1.  Develop the model on paper and gather the following information:

    1.  What information is required in and out of the model?
    2.  Define the exact set of new inputs and their interactions (i.e., if one
        set is defined, perhaps another one is not required?)

2.  Decide where the model will reside?

    1.  Does it fit within an existing application (i.e. *reo*,
        *resilience\_stats*, *proforma*, etc.)?
    2.  Or do you need to create a new applications/end-point for it?

3.  Create a new branch off of the *develop* branch (*develop* is either of your
    local *clone* or *fork* - depending on whether you plan to contribute back
    to REopt Lite).

4.  Create a new **unit test** within the application folder where the code will
    reside.

    1.  Write the outline of the test which will drive the code you write.

    2.  Keep updating the test as you develop the feature further.

    > NOTE: Unit test is helpful in multiple ways. The test (or more
    > appropriately the skeleton of the unit test in the beginning), when
    > complete, will serve as the test-bed to prove that your new feature does
    > what your mathematical formulation says. But during the process of
    > development, keep running the test at various stages- the error messages
    > are very helpful in debugging as you develop!

5.  Add new inputs and outputs in the respective .py files -
    [inputs](https://github.com/NREL/reopt_api/blob/develop/reo/nested_inputs.py)
    and
    [outputs](https://github.com/NREL/reopt_api/blob/develop/reo/nested_outputs.py).

6.  Are there inputs/outputs that need to be saved in the database? Add them to
    [models](https://github.com/nrel/reopt_api/blob/develop/reo/models.py), and
    then **migrate the database**.

    > NOTE: whenever a new input or output is added to REopt Lite, it is
    > necessary to add it to the database using the following two commands:
    >
    > Assuming your terminal is open in the MY-API-FOLDER (the folder is
    > described
    > [here](https://github.com/NREL/reopt_api/wiki/Installing-the-API)):
    >
    > ​ `python manage.py makemigrations`
    >
    > After running the above command, you will find an automatically created
    > .py file in
    > [migrations](https://github.com/nrel/reopt_api/tree/develop/reo/migrations)
    > folder for the new input/output. Then run the following command to migrate
    > the database:
    >
    > ​ `python manage.py migrate`

7.  In [scenario
    builder](https://github.com/NREL/reopt_api/blob/develop/reo/scenario.py),
    setup the technology and/or load representations defined in the previous
    step. Scenario builder is called every-time API is called.

8.  Update the
    [data-manager](https://github.com/NREL/reopt_api/blob/develop/reo/src/data_manager.py)
    so that the JuMP [optimization
    kernel](https://github.com/NREL/reopt_api/blob/develop/reo/src/reopt.jl)
    receives the information from the newly created model in a format it
    currently understands.

9.  Update the [optimization
    kernel](https://github.com/NREL/reopt_api/blob/develop/reo/src/reopt.jl)
    (JuMP model) with the additional constraints you have formulated for the
    feature, using the variable names that were defined in the data-manager. Add
    additional outputs which come with the new feature at the end of the JuMP
    code.

10. Parse outputs from the optimization kernel in the resulting post-processing
    [module](https://github.com/NREL/reopt_api/blob/develop/reo/process_results.py),
    make sure that the newly created outputs are added to nested\_outputs.py
    (Step 5 above)

11. Test that the full information flow works within your test case (using the
    same unit test that was created in Step 4)

12. Run the full test-suite of REopt Lite API using `python manage.py test` to
    make sure that the newly created feature has not impacted the existing
    functionalities of the tool

    > NOTE: If you are planning to contribute back to REopt Lite repository,
    > running the full test-suite to show that your enhancement doesn't break
    > existing features is necessary. Even if you don't plan to send a Pull
    > Request, running the full test-suite after completing the feature is a
    > great idea for sanity checking the new feature.

Example-driven Process Explanation
----------------------------------

To answer the questions posed in the beginning of this guide in the context of
the steps defined above, consider a case study where the objective is to add
*thermal load* into the REopt Lite API. In this situation, the problem
definition (for modifying the code to add new feature) can be laid out as
follows.

### Problem definition

1.  Define a new set of inputs, grouped as *LoadProfileThermal*
    1.  Inputs that allow specification of thermal load (possible as two
        separate loads, heating, and cooling), as time series, annual, or
        monthly values
    2.  Inputs that allow specification of critical loads in outage events
2.  Add the inputs into the API and the database
3.  Add the inputs to the data\_manager
4.  Add them to the JuMP optimization kernel
5.  Retrieve relevant outputs from the JuMP module and channel them back to the
    final outputs

> **NOTE**: this guides assumes that at this point you have the *mathematical
> model* for the feature under development pinned down. The process described
> here is for coding the model in this software stack. For getting familiar with
> REopt Lite's Mixed-Integer-Linear-Programming formulation, refer to the
> [Mathematical
> formulation](https://github.com/NREL/reopt_api/wiki/REopt-Mathematical-Model-Documentation)
> document.

Defining the Model
------------------

In this step, determine the information required to be fed into the model. We
are defining *LoadProfileThermal* as the new feature. It is intended to add
thermal load to REopt Lite (the current version only models electric loads).
Figure 1 shows an example sketch for determining the input variable options and
names. It is important to define the exact set of new inputs and their
interactions (notice the use of *OR* in the second block of Figure 1 to
understand the interactions).

Also, note that the good variable names for the REopt code would be descriptive,
with units at the end. API inputs follow the ***snake-case*** convention (lower
case words separated by underscores).

> NOTE: as an exception - for the optimization kernel (JuMP model), the variable
> name convention is ***CamelCase***.

![Figure 1 - Defining the model inputs](images/defining_model.PNG)

Finding the Module in which Model will Reside
---------------------------------------------

The [Structure of the
API](https://github.com/NREL/reopt_api/wiki/Structure-of-the-API) document
enlists various endpoints in the REopt API. These endpoints are developed to
modularize the framework for performing well-defined sub-tasks relatively
independently. ***reo*** is the primary endpoint for running REopt API. Figure 2
shows where LoadProfileThermal model is planned to reside within the *reo*
endpoint.

![Figure 2 - Endpoint allocation for new
feature](images/allocating_endpoint.PNG)

Git Work Flow
-------------

Before proceeding with the following steps, make sure that you have branched out
from your local *develop* branch. Run the following commands in the terminal for
the same (assuming you are in MY-API-FOLDER):

    `git branch`

If the branch is **develop**, then pull the latest from the remote develop using
the following command (if your goal is keep your feature branch updated with the
latest development version):

    `git pull remote develop`

Now create a new feature branch (and check it out in parallel) with the name of
your choice using the following command:

    `git checkout -b <feature-branch-name-without-spaces>`

> NOTE: you may want to periodically merge the updates from **remote *develop***
> to your feature branch. Be on lookout for merge conflicts when you do so!
> Refer to this
> [git-cheatsheet](https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf)
> for learning commands for the periodic updates and more.

Creating New Test
-----------------

REopt API strongly recommends ***test driven development*** methodology.
So,creating a new test dedicated to check the functionality of the new feature
is very important. Figure 3 shows the sub-folder under reo endpoint, where you
will be adding the new test. Note that the test file names start with *test* and
rest of the words in the test filename are descriptive of the functionality
being tested.

![Figure 3 - Creating a new test](images/unit-test-location.PNG)

The quickest way to get started with writing the test is to copy an existing
test file, and rename it (to *test\_thermal\_load* for this example). Inside the
file, make sure to rename the *class* name (to *ThermalLoadTest* for this
example) and delete all the old tests (the functions starting with *def*).

Throughout the development process, you wil be coming back to this test. By
updating the input data (Which may be a json post) with the new inputs you have
defined, you will be able to check the functionality as you write various pieces
of code to model it from end-to-end. At the end, you will update the *expected*
and *obtained* values at the end of the test to compare the actual output with
how you expect the model to perform.

Coding the new feature
----------------------

Steps (with snapshots of the example code): 1. Add new inputs and outputs:

![Figure 4 - adding input](images/adding-input.png)

As shown in Figure 4 above, a new group named **LoadProfileThermal** is created
under the **Site** nesting in **nested\_inputs.py** file. A new variable named
**loads\_kw** is created that takes in the time-series input.

![Figure 5 - adding output](images/adding-output.png)

As shown in Figure 5 above, a new group is created in **nested\_outputs.py**
under the **Site** nesting, named **LoadProfileThermal**. A variable named
**annual\_calculated\_kwh** is created under this group. This variable change
should also be updated in **nested\_to\_flat.py**.

> NOTE: notice that the variable name is descriptive enough to convey the
> information being held in it, it is also appended with ***kwh*** to keep track
> of the unit.

2.  Create/update unit test

This step is being repeated here to show the snapshots and emphasize on the
utility of the error messages which the *incomplete* unit test throws.

When the new input is defined, add it to the unit test **post**, as shown in
Figure 6 below:

![Figure 6 - updating input post for unit test](images/unit-test-post.png)

Then create a new test function within the unit test file, as shown in Figure 7
below:

![Figure 7 - updating test function in the unit test](images/unit-test-def.png)

Now when you run the test using:\
`python manage.py test reo.tests.test_thermal_load.ThermalLoadTest`\
It will fail. And that's okay. The purpose of running the test before coding the
complete feature is to get a feel of missing components by looking at the error
messages. See if you find the error message in Figure 8 to be somewhat
intuitive!

![Figure 8 - unit test failing](images/unit-test-error.png)

> NOTE: when you make changes to the code in your newly created *feature
> branch*, make sure to add and commit the pieces your are coding **often**. The
> common workflow is to check the status (using `git status`), add the new files
> (using `git add <file-name with relative path>`), and commit them (using
> `git commit -m "<succinct yet relevant commit message>"`). When you check the
> status, it shows exactly which new files are added and which ones are
> modified, see the snapshot in Figure 9 below:

![Figure 9](images/git-status-snap.PNG)

3.  Update models

When a new variable is created that needs to be saved to the database, it must
be added to models. **models.py** is the crux of the Django database
interaction. Figure 10 shows an example of adding this new LoadProfileThermal
model to models.py:

![Figure 10](images/add-variable-to-models.png)

Then update the **make\_response** function in the same file by adding
*LoadProfileThermal* to the `site_keys` list, as shown in Figure 11 below:

![Figure 11](images/update-make-response.png)

At last, migrate the database. \> NOTE: before executing the following migration
commands, make sure that you are on local database by running the following
command:\
`$APP_ENV`\
if the output is `local` - you are good.

Run the following two commands:

`python manage.py makemigrations`

`python manage.py migrate`

4.  Update technology and/or load representation

The technology models in REopt Lite are constructed in
[**techs.py**](https://github.com/NREL/reopt_api/blob/develop/reo/src/techs.py)
and if any technology is added in the feature (for the example being discussed
here, there is no new generation technology, it is only a new type of load being
added).

For the case when a new technology is added, you may need to code custom steps,
such as construction of a production factor list (called prod\_factor)from a
resource data api, or create time-series load data from profiles or annual
inputs. To add such functions, new .py files of these technology models can be
added to `My-API-FOLDER/reo/src` folder.

Following up on the current example (*LoadProfileThermal*), we will add a file,
`My-API-FOLDER/reo/src/load_profile_thermal.py` to house a customized model for
thermal load. See Figure 12 below for the code-snippet of
**load\_profile\_thermal.py**. This class takes in the user input profile (if
given), otherwise constructs list of zeros. Then the annual total thermal load
is calculated. Notice, a **dfm** input is passed to the *LoadProfileThermal*
function, which is a **DataManager** object. A method named `add_thermal_load`
needs to be added to
[data\_manager.py](https://github.com/NREL/reopt_api/blob/develop/reo/src/data_manager.py).

![Figure 12](images/load-profile-thermal.png)

5.  Update scenario builder

[scenario.py](https://github.com/NREL/reopt_api/blob/develop/reo/scenario.py)
initializes all the relevant models for the current scenario (which is specified
in the input post).

First, import the LoadProfileThermal model created in the previous step using:

`from reo.src.load_profile_thermal import LoadProfileThermal`

Then create an object for holding the output from the *LoadProfileThermal*
model, as shown in Figure 13:

![Figure 13](images/scenario-builder.png)

> NOTE: Internal variables which weren't provided as inputs but were calculated
> within the feature model (for example *annual\_kwh* in this case) may also
> need to saved in the database for retrieval during post-processing phase.
> There a couple of options to propagate such variables to the final results: -
> Have the optimization kernel (JuMP model) calculate this variable and return
> it to the post-processing module along with other outputs. - Alternatively,
> pass on the variable (along with its value) to the JuMP model (`reopt.jl`
> file) by adding it to the **data\_manager.py**, this value can then be
> retrieved in the post-processing module. - OR, save the internal variable to
> the database within **scenario.py** (this option is shown in Figure 13 above).
> But it is important to note that database calls within scenario.py increase
> the execution time. Therefore, it option isn't recommended.

6.  Update data manager

Make sure that the new input variables make it to data\_manager's
**reopt\_inputs** and **reopt\_inputs\_bau** dictionaries as shown in the Figure
14 below. These inputs are passed on to the optimization kernel (JuMP model).

![Figure 14](images/data-manager.PNG)

7.  Modify JuMP model

Add/modify the variables, constraints, objective function, and output variables
in this model based on your mathematical formulation. Refer to [Mathematical
formulation](https://github.com/NREL/reopt_api/wiki/REopt-Mathematical-Model-Documentation)
document for further details.

8.  Update result post-processing module

Add another *elif* clause to read back the results from JuMP Model (Figure 15
below)

![Figure 15](images/process-results.PNG)

> NOTE: At this point, the feature is complete. Now run the unit test again.
> Don't be surprise if the test doesn't pass. Read the error message. You will
> almost certainly have to debug errors before the feature becomes functional as
> you desire it to, both in python modules and the JuMP model.

Test and test again!
--------------------

Once the feature development is complete and the code is running without
hiccups, run the new unit test you wrote previously using
`python manage.py test reo.tests.test_thermal_load.ThermalLoadTest`. Make sure
that the expected output matches with the actual one.

After that, run the complete test-suite using `python manage.py test`. If all
the tests are passing in the suite, that means your feature is behaving as
intended (and not impacting the functionality of other features inadvertently).

Development Guidelines
----------------------

• Have a solid plan on paper before starting to code; i.e. the mathematical
model and clearly defined inputs and outputs.

• Fork off of the [repository](https://github.com/NREL/reopt_api) and the clone
your fork locally (read through the details provided on Docker Setup page)

• Use Test Driven Development

-   To flesh out the workflow as you develop

-   To ensure full operation of the model with the code you are adding

-   To leave yourself with defined access into the code of interest

-   To give other developers a way to test if they have broken your code

• Don't forget to the migrate the database whenever you add new inputs or
outputs to the model

• Commit often; use succinct yet relevant commit messages

• Issue a pull request into original repository when ready for review
