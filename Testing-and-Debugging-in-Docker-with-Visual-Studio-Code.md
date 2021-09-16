Visual Studio Code (VSCode) has some really nice integration features for Docker. Install the "Remote – Containers" extension for VSCode. See [detailed documentation of Remote - Containers](https://code.visualstudio.com/docs/remote/containers) for setup instructions. VSCode also has a nice Docker and Git extension to interface with both of those tools, so it can really be a complete IDE for API development.

### Running tests inside of the "django" container for debugging in VSCode 

We are going to use VSCode’s “Remote – Containers” extension to open up VSCode from “within the container” and then run a test (`python manage.py test reo.tests.test_xyx`) using the Python extension to allow for nice debugging features like setting breakpoints dynamically during the test runtime, interfacing with local variables, and stepping through the code. 

Navigate to the “Remote – Containers” extension, and click on the "attach to container" icon the first time you do this. folder icon to the right of the django container (`reopt_lite_api_django_1`) which opens up a VSCode window in “attach mode” (attaches to the container). 

![Figure 1 - Select the container to remote into in the Remote-Containers extension](images/Remote-Containers.PNG)

The picture below shows what the VSCode window looks like when it opens within the container. The first time you open up the container, you’ll have to open up the folder within the linux-based container which contains the repository code (the whole repo was copied into the container file system); this is in the `/opt/reopt` directory. 

After you've opened the folder the first time, VSCode will store the location of this file in the .vscode/dev_container.json file so you won't have to navigate to that folder each time you open and close the remote connection to the container (even if you delete the container!).

Note, the repo code is “mounted” from your local machine to this container’s folder, and any changes made here will also be made on your local machine.

Install the Python extension in your container.

#TODO add to troubleshooting section? Add the Python 3.6.10 environment as your Python interpreter (from /usr/local/bin/python). If Python is not showing up as a debug option, move on to the next step “Set up launch.json file”) and then come back to this and hopefully Python should be an option 

Go to the Python extension in your VSCode. The first time you do this it will ask you to make a launch.json file which you should do. 

#TODO Add to troubleshooting section: If it doesn’t already exist, create a launch.json... can try “Run>>Open Configurations...”, or “Run>>Add Configuration...”. Dylan said he may have done something like “Run and Debug Setup”. For me (Kathleen) none of those worked but I think I just hit “Run>>Start Debugging” and that seemed to create this? 

Make your launch.json file look like this, but replace `test_your_file` with whatever test you want to run (also make the name whatever you want). 
```
{
    "version": "0.2.0",
    "configurations": [
       { 
            "name": "Python: manage.py test", 
            "type": "python", 
            "request": "launch", 
            "program": "${workspaceFolder}/manage.py", 
            "console": "integratedTerminal", 
            "args": [ 
                "test", 
                "reo.tests.test_your_file", 
            ] 
       }
    ]
}
```

Now you can set breakpoints wherever in the code, and use the Python extension to “run” (which runs in debug mode and will stop at your breakpoints – see picture below). You will get a nice “locals” and “globals” window to see the status of all the objects at the state of the breakpoint. You can drop more breakpoints in as needed, and step through the code using the Python extension feature. 

 