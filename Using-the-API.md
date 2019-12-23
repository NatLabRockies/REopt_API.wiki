# Using the API



If you just want to use the REopt Lite API (and not modify the code or host the API on your own server) then you can access our production version of the API via the [NREL Developer Network](https://developer.nrel.gov/docs/energy-optimization/reopt-v1/).

This guide for modifying the code to build additional functionalities you desire. Please take a look at the [The structure of the API](https://github.com/NREL/reopt_api/wiki) to get an overview of the full software stack before getting started with code-modifications. Also, you will need to have the code downloaded and development environment set-up on your machine to be able to make modifications. For installation instructions refer to [Installing the API](https://github.com/NREL/reopt_api/wiki/Installing-the-API) guide. 

At last, if you would like your modifications (bug-fixes or new features) to be included in the tool, please refer to the [Contributing to REopt Lite](https://github.com/NREL/reopt_api/blob/develop/CONTRIBUTING.md) document.

In this document, the following questions are answered:

1. [How to add a new model?](#how-to-add-a-new-model)
2. [What is required to bring new information in?](#what-is -required-to-bring-new-information-in)
3. [How does that information pass down to the optimization kernel?](#how-does-that-information-pass-down-to-the-optimization-kernel)
4. [How to retrieve additional outputs?](#how-to-retrieve-additional-outputs)
5. [How to add additional workflows?](#how-to-add-additional-workflows)

Also, following the suggestions provided in [Development Guidlines](#development-guidelines) section will help your development process get streamlined and effective. 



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

• Have a solid plan on paper before starting to code.

• Fork off of the [repository](https://github.com/NREL/reopt_api) and the clone your fork locally 

• Use Test Driven Development 

* To flesh out the workflow as you develop

* To ensure full operation of the model with the code you are adding

* To leave yourself with defined access into the code of interest

* To give other developers a way to test if they have broken your code

• Don't forget to the migrate the database whenever you add new inputs or outputs to the model

• Issue a pull request into original repository when ready for review