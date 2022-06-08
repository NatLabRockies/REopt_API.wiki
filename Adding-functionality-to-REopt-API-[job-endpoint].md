The following steps need to be taken if there is new functionality that has been added to REopt.jl package or existing functionality needs to be transferred from REopt API REO -> REopt API JOB endpoint.

1. What model are you trying to bring into JOB?
- Open REO -> nested_inputs and REO -> nested_outputs files along with REO -> Validators.py and collect information on this functionality.
- Find a test case: check the REopt.jl branch which you will be developing / testing against for a test case json file.

2. Establish a baseline for results validation
- Move into the correct branch in your local dev'ed REopt and REopt_API. Ideally, create a new Julia project which points to the dev'ed Julia package where you can run the test case.
- Look at the input/output structs in Julia code / results from above test for a list of fields that needs to be included in the model.
- Start Postman and use the JSON from above test as your POST.

3. Get cracking: launch docker containers in nojul configuration, launch julia http server, and open JOBS-> Models.py file
- Create an outline for the class that will be added based on existing input and output classes in Models.py
-- Make sure to include the clean function with `pass` for the time being.
- Update the following files with your new classes. ExistingBoilerInputs and ExistingBoilerOutputs are being used as example here:

Jobs -> Models.py
- update get_input_dict_from_run_uuid

Jobs -> Validators.py
- Add input class to imports
- Update self.objects in InputValidator class

Jobs -> Views.py
- Add input and output classes to import statement
- Add input class to help() function
- Add output class to outputs function
- Go through results function and add both input and output classes as needed<br>

Jobs -> process_results.py
- Add output class to imports and update process_results function

4. Add the fields that need to be transferred to new classes in models.py ***ideally one-at-a-time*** to avoid issues.
- After each field is added, run a migration, and run the test JSON files via POSTMAN to ensure the model solves
- Repeat for all fields for input and output classes

5. Once all fields have been added, ensure that results are same via API and directly with Julia. Next, we need to align the files created under JOBS -> Migrations with whats available here: https://github.com/NREL/REopt_API/tree/master/job/migrations. The idea is that all your changes will be included in one migration file so as to cleanly build on top of migrations already in the Master branch.
- To do so, in your branch delete the migration files which have been created locally so as to match your migrations folder with whats in Master.
- Run and apply a migration. This will make sure all your changes are neatly captured in a single migration file without conflicting with whats in production.

6. Now we can work on adding validations for recently added fields. See Validations section for more information.
- Refer to REO->Validators.py for any existing validations that need to be transferred over. You can also check the comments in Julia code on required input fields or possible set of input fields.
- Add any intra-model validations to clean method within the class
- Add any inter-model validations to cross-clean method in validators.py file
- Be sure to test the API frequently so as to not break anything!

## Issues?
- Existing documentation on troubleshooting Docker development are very helpful if the JSON should work but isnt working.
- Sometimes if many changes have been made, it might be a good idea to restart docker and compose the containers again.
- When docker-compose command runs, pay attention to the output. It can contain ERROR statements from postgres db where you might need to delete the db and recreate it.
- If you have an instance where a POST works directly with Julia but returns infeasible model with the API, do the following:
-- Send a GET with the failed run_uuid to see how the API populated/processed default fields
-- Paste any techs of concern into your baseline test case and expect to get the same erroir 


1. First we create a baseline test case directly with DEV'ed Julia to understand the inputs and outputs
2. Then we update files under Job endpoint to account for new input / output fields
3. Run migrations and restart docker/django
4. Use Postman to run the same test as 1. but through your local API. If everything is right, results from 1 and 4 should be the same!

## Starting development
1. Make sure REopt API code and REopt.jl code are in the correct branches
2. Run the docker-compose command to launch docker containers
    1. Make sure to launch docker software prior to this to prevent docker from erroring out.
    2. DEV reopt, switch to the right branch, then make sure you run the .nojul version of docker-compose up command
        1. Open a new terminal window and go to julia_src folder in REopt_API folder. Type: julia --project=. http.jl to launch the Julia server
3. Pause here and ensure that the docker terminal and julia terminal have no errors listed
    1. If there is a missing data migration you will see the following in docker output:
        1. Open command line for docker container and run the following commands. You should see an OK response if commands are successful<br>
             *python manage.py makemigrations*<br>
             *python manage.py migrate*<br>
![migrations](https://user-images.githubusercontent.com/83797218/170482340-f234204d-d53f-4530-8b2f-d510726a41ba.jpg)
    2. If there are no migrations pending, you should see the following text in docker startup outputs:
![no_migrations](https://user-images.githubusercontent.com/83797218/170482358-ac2028fd-eabb-4cad-bce9-5b2b43750241.jpg)
    3. You can also come across corrupt migration files which are not in sync with the code. For example the data type of a field might have changed and gotten migrated again. In this case, isolate and delete the most recent data migration file(s) where the type mismatch might have been introduced.

## Transferring functionality from REO to JOB

We are primarily concerned with the data points which can be accepted as inputs and sent as outputs via the REopt API. Therefore, the transfer process entails switching files between REO and JOB endpoints

### Determine the set of fields that need to be transferred

A. Run the functionality directly with Julia
Since the inputs to julia package can be different from inputs to REO, it is best practice to run the functionality directly in Julia to see the inputs and outputs. This can be done by:
1. Switch to the branch of your choice in REopt.jl
2. Create a new julia project folder and new project environment, and in it create a simple test case (or import the test case from REopt.jl if it exists)
3. Run the test case of interest against the right julia branch
4. Save the input as json.

B. Under REO folder, we are interested in the following files
1. Nested_inputs.py and nested_outputs.py
2. Models.py: this file along with the files from 1 inform us on which fields can be accepted by REO endpoint for a given input key along with default values, value types, replacement sets, and if a field can be null or blank.
3. Validators.py: this file contains any data validation performed on input data

C. Using the structure of keys in inputs and outputs from A. and information about fields from B. open the following files from JOB folder:
1. Models.py (i.e. data model)
    - Create input and output classes for new input and output keys
    - Make sure to add a clean function at the end of the class even if it simply does 'pass'
    - Update get_input_dict_from_run_uuid function with your changes
2. Process_results.py
    - Update imports to include output classes created in prior step.
    - Update process_results() with your output keys.
3. Validators.py
    - update the imports and list of input classes to include new input class
    - Add new input classes to InputValidator class -> objects
4. Views.py
    - update imports to include inputs and outputs classes of new model
    - Update help, results, and output functions with your new input/output keys
5. If everything is saved, the djano terminal should have picked up on changes to the data model. Open the Django CLI from Docker containers and run following to migrate:
    - Python manage.py makemigrations
    - Python manage.py migrate
6. Restart docker to ensure that new data migration files have been implemented and there are no inconsistencies between data model and what the database expects.

D. TEST the API: open postman and send the input json file saved from A.4 to your local job endpoint with updated code [use Postman?].
1. Closely monitor the docker and julia terminal windows for status updates and errors
2. If the input ran error free in A, then any errors can only come from API updates
3. If a field is erroring out, its probably because its input type is incorrect. For example the user can provide fuel_cost_per_mmbtu as a scalar, but the API expects a vector as input. This mismatch can be accounted for under clean function of a class as follows:<br>
![image](https://user-images.githubusercontent.com/83797218/170487537-93b350b7-7882-4ae2-b77d-d3602fc8c301.png)
4. If REopt successfully solves, get the response through Postman and compare the output fields with Julia output from A.

## Validations
1. clean_fields - django's inbuilt capability which validates input fields
2. clean - custom validation within an input / output class
3. cross_clean - validation across input classes (see cross_clean() under validators.py. Example: make sure all values are upsampled or downsampled per Settings.time_steps_per_hour.
4. Refer to REO->Validators.py for any existing validations that need to be transferred over. 




