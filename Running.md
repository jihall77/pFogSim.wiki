This will briefly describe what the simulator is doing while running. It should be noted that much of what the simulator will be doing is in the domain of CloudSim, which is outside of my current abilities as a writer to describe. However, I will describe what this simulator is doing while running since that is easier to get around. If you intend to learn more about CloudSim, please visit the github posted in the Introduction or at their website [here](http://www.cloudbus.org/cloudsim/).
## Scheduling
  The simulator's scheduling system is significant since it is integral to understanding what is happening. The queue system can easily be described if we have an example of code from SimManager.java in the method startEntity()
```             schedule(getId(), 5, CHECK_ALL_VM);
		schedule(getId(), SimSettings.getInstance().getSimulationTime()/100, PRINT_PROGRESS);
		schedule(getId(), SimSettings.getInstance().getVmLoadLogInterval(), GET_LOAD_LOG);
		schedule(getId(), SimSettings.getInstance().getSimulationTime(), STOP_SIMULATION);
```
Here we can figure out that when schedule is called, we are adding something to the queue. The getId() is the object's Id, the second argument is the time at which this needs to happen, and the third argument is the flag associated with the scheduling. There are many flags:
```
                 CREATE_TASK 
                 CHECK_ALL_VM
                 GET_LOAD_LOG
                 PRINT_PROGRESS
                 STOP_SIMULATION
                 RESPONSE_RECEIVED_BY_MOBILE_DEVICE
                 RESPONSE_RECEIVED_BY_CLOUD
                 REQUEST_PROCECESSED_BY_CLOUD
                 CREATED
                 UPLOADING
                 PROCESSING
                 DOWNLOADING
                 COMPLETED
                 REJECTED_DUE_TO_VM_CAPACITY
                 etc...
```
And many of these should be self-explanatory (or will be once working on the code). These flags will all cause different actions to occur within the simulation. One of the consistent examples of a scheduling occurs with the flag *PRINT_PROGRESS* because it reschedules itself after printing the progress through the simulator. In a switch statement, the flag leads to case *PRINT_PROGRESS* in SimManager. This sections of the code then proceeds to check to see if any tasks need to be relocated to a more appropriate node to ensure efficiency. How these simulated applications are assigned to nodes depends on the orchestrator type. After migrating any services, the program will print out a percentage on the screen to show it is working still.

## Life Cycle of a Task/Event
  For each task/event on the network, there is a specific cycle it must go through: Creation, Processing, and Termination. 
### Creation
  When an event is produced by a mobile device, it is submitted to the mobileDeviceManager and is eventually located a device in the network to run on. This is done many different ways that all depend on the orchestrator used. An example would be if the the Edge-only orchestrator is used, the task will locate a node on the edge of the network (lowest-level Fog node) that is capable of running the task/application with a preference of proximity.
### Processing
  Once a task/application has found a node to be run on, it is scheduled to be completed at a later time (primarily due to the fact that we aren't actually running these tasks, just simulating their execution). The resource usage of the task is noted such that there is never an unrealistic amount of services deployed on any one node at a time. If the originating device changes its wireless access point during this time (which is checked during *PRINT_PROGRESS*) the task is "told" this to ensure it has the correct return path.
### Termination
  The app deployed on the fog node will terminate at its scheduled time (or when the simulation ends) and attempt to relocate its originating device to complete its execution. The details of what is done here obviously depend on the application being run. However, it can be assumed that some data will be transfered back to the mobile device that sent the request. 
