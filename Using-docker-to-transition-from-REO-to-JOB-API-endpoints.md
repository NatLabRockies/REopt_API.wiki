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
-- Paste the techs of concern from GET response into your baseline test case and run directly with Julia package. You *should* get the same error. Now you can troubleshoot the error outside the API and make adjustments to Model.py accordingly.

## Validations
1. clean_fields - django's inbuilt capability which validates input fields
2. clean - custom validation within an input / output class
3. cross_clean - validation across input classes (see cross_clean() under validators.py. Example: make sure all values are upsampled or downsampled per Settings.time_steps_per_hour.
4. Refer to REO->Validators.py for any existing validations that need to be transferred over.