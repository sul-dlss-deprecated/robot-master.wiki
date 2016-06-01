Welcome to the SUL-DLSS Robots wiki!

The "robots" are a system of workflow tools and pipelines. There are 3 basic components:

* _Robot Master_ is a process that continually queues up work for each set of workflows
* The _Robots_ are a set of processes that execute the workflows (bundled in "robot suites"), such as `assemblyWF`'s `jp2-create`
* _Workflow Service_ is a database and API for managing all workflow data

Each environment has a Dashboard UI:

* [production](https://sul-lyberservices-prod.stanford.edu/robots/robotmaster)
* [test](https://sul-lyberservices-test.stanford.edu/robots/robotmaster)

Each robot belongs to a [robot suite that has its own github repo](https://github.com/sul-dlss/robot-master/wiki/How-to-restart-robots#robot-suite-repos-on-github).