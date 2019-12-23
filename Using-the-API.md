# Using the API



If you just want to use the REopt Lite API (and not modify the code or host the API on your own server) then you can access our production version of the API via the [NREL Developer Network](https://developer.nrel.gov/docs/energy-optimization/reopt-v1/).

This guide for modifying the code to build additional functionalities you desire. Please take a look at the [The structure of the API](https://github.com/NREL/reopt_api/wiki) to get an overview of the full software stack before getting started with code-modifications. Also, you will need to have the code downloaded and development environment set-up on your machine to be able to make modifications. For installation instructions refer to [Installing the API](https://github.com/NREL/reopt_api/wiki/Installing-the-API) guide. 

At last, if you would like your modifications (bug-fixes or new features) to be included in the tool, please refer to the [Contributing to REopt Lite](https://github.com/NREL/reopt_api/blob/develop/CONTRIBUTING.md) document.

In this guide, a feature development process is described by answering the following questions:

1. How to add a new model?

2. What is required to bring new information in?

3. How does that information pass down to the optimization kernel?

4. How to retrieve additional outputs?

5. How to add additional workflows?


>  NOTE: Following the suggestions provided in [Development Guidlines](#development-guidelines) section will help your development process get streamlined and effective. 



## Step-by-step process for new feature development

> NOTE: always remember to activate the virtual environment before working on the code-base! See [Installing the API](https://github.com/NREL/reopt_api/wiki/Installing-the-API) document for the process of activating the virtual environment.

1. Develop the model on paper:
   1. What information is required in and out of the model?
   2. Define th exact set of new inputs and their interactions (i.e., if one set if defined, perhaps another one is not required?)
2. Decide where the model will reside?
   1. Does it fit within an existing application (i.e. *reo*, *resilience_stats*, *proforma*, etc.)?
   2. Or do you need to create a new applications/end-point for it? 
3. Create a new branch off of the *develop* branch (*develop* is either from your local clone or fork - see docker documentation for details).
4. Create a new unit test within the application folder where the code will reside. 
   1. Write the outline of the test which will drive the code you write.  
   2. Update the test as you develop.
5. Add new inputs and outputs in the respective .py files - [inputs](https://github.com/NREL/reopt_api/blob/develop/reo/nested_inputs.py) and [outputs](https://github.com/NREL/reopt_api/blob/develop/reo/nested_outputs.py).
6. Are there inputs/outputs that need to be saved in the database?  Add them to [models](https://github.com/nrel/reopt_api/blob/develop/reo/models.py), migrate the database. 
7. In [scenario builder](https://github.com/NREL/reopt_api/blob/develop/reo/scenario.py), setup the technology and/or load representations defined in the previous step. Scenario builder is called every-time API is called. 
8. Update the [data-manager](https://github.com/NREL/reopt_api/blob/develop/reo/src/data_manager.py) so that the JuMP optimization problem receives the information from the newly created model in a format it can understand.
9. Update the [optimization-model](https://github.com/NREL/reopt_api/blob/develop/reo/src/reopt.jl) kernel with additional constraints, using the variable names that were defined in the data-manager. Add additional outputs at the end of the JuMP code.
10. Parse outputs from the optimization kernel in the resulting post-processing [module](https://github.com/NREL/reopt_api/blob/develop/reo/process_results.py), make sure that the newly created outputs are added to nested_outputs.py (Step 5 above)
11. Test that the full information flow works within your test case
12. Run the full test-suite of REopt Lite API using `python manage.py test` to make sure that the newly created feature has not impacted the existing functionality of the tool



## Example driven process explanation

To answer the give questions posed in the beginning of this guide in the context of the steps defined above, consider a case study where the objective is to add *thermal load* into the REopt Lite API. In this situation, the problem definition (for modifying the code) can be laid out as follows.

### Problem definition

1. Define a new set of inputs, grouped as *LoadProfileThermal*
   1. Inputs that allow specification of thermal load (possible as two separate loads, heating, and cooling), as time series, annual, or monthly values
   2. Inputs that allow specification of critical loads in outage events
2. Add the inputs into the API and the database
3. Add the inputs to the data_manager
4. Add them to the JuMP optimization kernal
5. Retrieve relevant outputs from the JuMP module and channel them back to the final outputs



> NOTE: this guides assumes that at this point you have the *mathematical model* for the feature under development pinned down. The process described here is for coding the model in this software stack. For getting familiar with REopt Lite's Mixed-Integer-Linear-Programming formulation, refer to the [Mathematical formulation](https://github.com/NREL/reopt_api/wiki/REopt-Mathematical-Model-Documentation) document.  



## How to add a new model?

words





## What is required to bring new information in?

words



## How does that information pass down to the optimization kernel?

words



## How to retrieve additional outputs?

words



## How to add additional workflows?

works



## Development Guidelines

• Have a solid plan on paper before starting to code; i.e. the mathematical model.

• Fork off of the [repository](https://github.com/NREL/reopt_api) and the clone your fork locally (read through the details provided on Docker Setup page)

• Use Test Driven Development 

* To flesh out the workflow as you develop

* To ensure full operation of the model with the code you are adding

* To leave yourself with defined access into the code of interest

* To give other developers a way to test if they have broken your code

• Don't forget to the migrate the database whenever you add new inputs or outputs to the model

• Issue a pull request into original repository when ready for review