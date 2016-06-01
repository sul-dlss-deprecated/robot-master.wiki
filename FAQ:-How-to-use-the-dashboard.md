There is a Dashboard UI for each environment:

* [production](https://sul-lyberservices-prod.stanford.edu/robots/robotmaster)
* [test](https://sul-lyberservices-test.stanford.edu/robots/robotmaster)
* [development](https://sul-lyberservices-dev.stanford.edu/robots/robotmaster)

The most relevant Dashboard UI are in primarily 2 tabs -- "RobotMaster" and "StatusBoard".

![](images/tabs.png)

## RobotMaster tab

### Section 1

This section shows which robots have work to do in their queues.

![](images/RobotMaster_Section1.png)

### Section 2

This section shows which robots are *currently* doing work on a druid. If this pipeline is not actively running data through it, then this section will be empty, like so:

![](images/RobotMaster_Section2.png)

### Section 3

This section shows which robots are currently running, waiting for work to do. The first column shows the machine and process ID for that robot instance.

![](images/RobotMaster_Section3.png)

### Section 4

This section shows which robot-masters are currently running for each workflow.

![](images/RobotMaster_Section4.png)


### StatusBoard tab

This tab shows the *current* state of the Workflow Service database, in the **active** table only -- these data do NOT include the *archived* workflow data. The columns are the metrics, and the rows are for each robot. 

* The *waiting* column shows how many druids are waiting for the prerequiste steps to run. 
* The *ready* column shows how many druids have met all prerequisite steps. 
* The *error* column shows how many druids failed during robot execution. 
* The *queued* column shows how many druids are currently in the Resque queue for that robot. 
* The *completed* column shows how many druids have successfully run. 

![](images/StatusBoard.png)

### Other tabs

The other tabs show details of the Resque/Redis implementation. That information is for very advanced usage only.

