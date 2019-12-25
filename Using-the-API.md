# Using the API

 
If you just want to use the REopt Lite API (and not modify the code or host the API on your own server) then you can access our production version of the API via the [NREL Developer Network](https://developer.nrel.gov/docs/energy-optimization/reopt-v1/).

This guide for modifying the code to build additional functionalities you desire. Please take a look at the [The structure of the API](https://github.com/NREL/reopt_api/wiki) to get an overview of the full software stack before getting started with code-modifications. Also, you will need to have the code downloaded and development environment set-up on your machine to be able to make modifications. For installation instructions refer to [Installing the API](https://github.com/NREL/reopt_api/wiki/Installing-the-API) guide. 

At last, if you would like your modifications (bug-fixes or new features) to be included in the tool, please refer to the [Contributing to REopt Lite](https://github.com/NREL/reopt_api/blob/develop/CONTRIBUTING.md) document.

In this guide, a feature development process is described. Firstly, in a succinct [step-by-step](#step-by-step-process-for-new-feature-development) format and then a [detailed process](#example-driven-process-explanation) is presented with an example model where the following questions are answered:

1. [How to define a new model?](#defining-the-model)

2. [Where will the new model reside](#finding-the-module-in-which-model-will-reside)?

3. [How to test if the intended functionality is working within the model](#creating-new-test)?

4. [How to *actually* code a new feature](#coding-the-new-feature)?!

5. [How do I know if the feature is working as intended](#test-and-test-again)?



>  **NOTE**: Following the suggestions provided in [Development Guidlines](#development-guidelines) section will help your development process get streamlined and effective. 



## Step-by-step process for new feature development

> **NOTE**: always remember to activate the virtual environment before working on the REopt Lite code! See [Installing the API](https://github.com/NREL/reopt_api/wiki/Installing-the-API) document for the process of activating the virtual environment.

1. Develop the model on paper and gather the following information:

   1. What information is required in and out of the model?
   2. Define the exact set of new inputs and their interactions (i.e., if one set is defined, perhaps another one is not required?)

2. Decide where the model will reside?

   1. Does it fit within an existing application (i.e. *reo*, *resilience_stats*, *proforma*, etc.)?
   2. Or do you need to create a new applications/end-point for it? 

3. Create a new branch off of the *develop* branch (*develop* is either of your local *clone* or *fork* - depending on whether you plan to contribute back to REopt Lite).

4. Create a new **unit test** within the application folder where the code will reside. 

   1. Write the outline of the test which will drive the code you write.  

   2. Keep updating the test as you develop the feature further.

   > NOTE: Unit test is helpful in multiple ways. The test (or more appropriately the skeleton of the unit test in the beginning), when complete, will serve as the test-bed to prove that your new feature does what your mathematical formulation says. But during the process of development, keep running the test at various stages- the error messages are very helpful in debugging as you develop! 

5. Add new inputs and outputs in the respective .py files - [inputs](https://github.com/NREL/reopt_api/blob/develop/reo/nested_inputs.py) and [outputs](https://github.com/NREL/reopt_api/blob/develop/reo/nested_outputs.py).

6. Are there inputs/outputs that need to be saved in the database?  Add them to [models](https://github.com/nrel/reopt_api/blob/develop/reo/models.py), and then **migrate the database**. 

   > NOTE: whenever a new input or output is added to REopt Lite, it is necessary to add it to the database using the following two commands:
   >
   > Assuming your terminal is open in the MY-API-FOLDER (the folder is described [here](https://github.com/NREL/reopt_api/wiki/Installing-the-API)):
   >
   > ​    `python manage.py makemigrations`
   >
   > After running the above command, you will find an automatically created .py file in [migrations](https://github.com/nrel/reopt_api/tree/develop/reo/migrations) folder for the new input/output. Then run the following command to migrate the database:
   >
   > ​    `python manage.py migrate`

7. In [scenario builder](https://github.com/NREL/reopt_api/blob/develop/reo/scenario.py), setup the technology and/or load representations defined in the previous step. Scenario builder is called every-time API is called. 

8. Update the [data-manager](https://github.com/NREL/reopt_api/blob/develop/reo/src/data_manager.py) so that the JuMP [optimization kernal](<https://github.com/NREL/reopt_api/blob/develop/reo/src/reopt.jl>) receives the information from the newly created model in a format it currently understands.

9. Update the [optimization kernal](https://github.com/NREL/reopt_api/blob/develop/reo/src/reopt.jl) (JuMP model) with the additional constraints you have formulated for the feature, using the variable names that were defined in the data-manager. Add additional outputs which come with the new feature at the end of the JuMP code.

10. Parse outputs from the optimization kernel in the resulting post-processing [module](https://github.com/NREL/reopt_api/blob/develop/reo/process_results.py), make sure that the newly created outputs are added to nested_outputs.py (Step 5 above)

11. Test that the full information flow works within your test case (using the same unit test that was created in Step 4)

12. Run the full test-suite of REopt Lite API using `python manage.py test` to make sure that the newly created feature has not impacted the existing functionalities of the tool

    > NOTE: If you are planning to contribute back to REopt Lite repository, running the full test-suite to show that your enhancement doesn't break existing features is necessary. Even if you don't plan to send a Pull Request, running the full test-suite after completing the feature is a great idea for sanity checking the new feature.



## Example-driven Process Explanation

To answer the questions posed in the beginning of this guide in the context of the steps defined above, consider a case study where the objective is to add *thermal load* into the REopt Lite API. In this situation, the problem definition (for modifying the code to add new feature) can be laid out as follows.

### Problem definition

1. Define a new set of inputs, grouped as *LoadProfileThermal*
   1. Inputs that allow specification of thermal load (possible as two separate loads, heating, and cooling), as time series, annual, or monthly values
   2. Inputs that allow specification of critical loads in outage events
2. Add the inputs into the API and the database
3. Add the inputs to the data_manager
4. Add them to the JuMP optimization kernel
5. Retrieve relevant outputs from the JuMP module and channel them back to the final outputs



> **NOTE**: this guides assumes that at this point you have the *mathematical model* for the feature under development pinned down. The process described here is for coding the model in this software stack. For getting familiar with REopt Lite's Mixed-Integer-Linear-Programming formulation, refer to the [Mathematical formulation](https://github.com/NREL/reopt_api/wiki/REopt-Mathematical-Model-Documentation) document.  




## Defining the Model

In this step, determine the information required to be fed into the model. We are defining *LoadProfileThermal* as the new feature. It is intended to add thermal load to REopt Lite (the current version only models electric loads). Figure 1 shows an example sketch for determing the input variable options and names. It is important to define the exact set of new inputs and their interactions (notice the use of *OR* in the second block of Figure 1 to understand the interactions). 

Also, note that the good variable names for the REopt code would be descriptive, with units at the end. API inputs follow the **_snake-case_** convention (lower case words separated by underscores).

>NOTE: as an exception - for the optimization kernal (JuMP model), the variable name convention is **_CamelCase_**.

![Figure 1 - Defining the model inputs](images/defining_model.PNG)




## Finding the Module in which Model will Reside

The [Structure of the API](https://github.com/NREL/reopt_api/wiki/Structure-of-the-API) document enlists various endpoints in the REopt API. These endpoints are developed to modularize the framework for performing well-defined sub-tasks relatively independently. **_reo_** is the primary endpoint for running REopt API. Figure 2 shows where LoadProfileThermal model is planned to reside within the *reo* endpoint. 

![Figure 2 - Endpoint allocation for new feature](images/allocating_endpoint.PNG)



## Creating New Test

REopt API strongly recommends **_test driven development_** methodology. So,creating a new test dedicated to check the functionality of the new feature is very important. Figure 3 shows the sub-folder under reo endpoint, where you will be adding the new test. Note that the test file names start with _test_ and rest of the words in the test filename are descriptive of the funtionality being tested. 

![Figure 3 - Creating a new test](images/unit-test-location.PNG)

The quickest way to get started with writing the test is to copy an existing test file, and rename it (to *test_thermal_load* for this example). Inside the file, make sure to rename the _class_ name (to _ThermalLoadTest_ for this example) and delete all the old tests (the functions starting with _def_). 

Thoroughout the development process, you wil be coming back to this test. By updating the input data (Which may be a json post) with the new inputs you have defined, you will be able to check the functionality as you write various pieces of code to model it from end-to-end. At the end, you will update the *expected* and *obtained* values at the end of the test to compare the actual output with how you expect the model to perform.

## Coding the new feature

words 



## Test and test again!

Once the feature development is complete and the code is running without hiccups, run the new unit test you wrote previously using `python manage.py test reo.tests.test_thermal_load.ThermalLoadTest`. Make sure that the expected output matches with the actual one. 

After that, run the complete test-suite using `python manage.py test`. If all the tests are passing in the suite, that means your feature is behaving as intended (and not impacting the funtionality of other features inadvertantly). 



## Development Guidelines

• Have a solid plan on paper before starting to code; i.e. the mathematical model and clearly defined inputs and outputs.

• Fork off of the [repository](https://github.com/NREL/reopt_api) and the clone your fork locally (read through the details provided on Docker Setup page)

• Use Test Driven Development 

* To flesh out the workflow as you develop

* To ensure full operation of the model with the code you are adding

* To leave yourself with defined access into the code of interest

* To give other developers a way to test if they have broken your code

• Don't forget to the migrate the database whenever you add new inputs or outputs to the model

• Commit often;  use succint yet relevant commit messages

• Issue a pull request into original repository when ready for review