This is a quick reference page for those who work with FabFlee.

## Doing a quick validation test
You can update your Flee code remotely (assuming you're using the machine "eagle_hidalgo") using:

`fabsim eagle_hidalgo sync_flee`

Next, you can perform a quick validation study using:

`fabsim eagle_hidalgo validate_flee:mode=Parallel,cores=14`

This will run for a while, and validate your code against UNHCR data from the Mali, CAR, Burundi and South Sudan conflicts.

FabSim3 will let you wait until execution completes. Upon completion, it will then return something like:
