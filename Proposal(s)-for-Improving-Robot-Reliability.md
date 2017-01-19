# The Problem(s)

- robot code that was previously working stops working ... without any changes to the robot code.
- robots that stop working don't trigger monitoring alerts
- robot processing problems often manifest as errors requiring SME developers to determine the cause
- robots are not restarted when VMs are rebooted

[Proposed Improvements](#proposed-improvements)

### What are we currently doing?

We currently monitor robots with a controller command that logs an ‘OK’ if the bluepill process is up, and an ‘ERROR’ if the bluepill process for any robot listed in the controller is down.

Nagios then checks for that OK in the log file and alerts if it finds an ERROR. 

Note that "does bluepill think the robot process is accepting jobs?" is a difference question from "is the robot process working?"  

Many robot failures are missed.

### What is going on?

There are a lot of different code-bases and VMs involved.  Each of these may have a problem, or the problem may be one of communication between code-bases or VMs (e.g. the API changed).

For example, here is a sketch, in list form, of how a web archiving Seed object is processed:

1. person creates `.tsv` file in correct format with correct metadata 
2. `was-registrar` rails app is used to upload `.tsv` file and then "register" the Seed.
3. `was-registrar` calls `dor-services-app` to register the Seed object and get a druid back (web service _API_!)
4. `dor-services-app`, which uses `dor-services` gem, calls `workflow` (java) app to ...
5. `robot-master` gets info from `workflow` to add jobs to `redis` queues 
6. `was-seed-preassemblyWF` from `was_robot_suite` is kicked off.  It has a number of discrete robot steps that depend on various VMs / code-bases.
7. `common-accessioningWF` is kicked off by last step of `was-seed-preassembly` (?).  It has a number of discrete robot steps that depend on various VMs / code-bases.
8. `was-disseminationWF` from `was_robot_suite` is kicked off by end of `common-accessioning`.  It has a single robot which determines the was-specific flavor of dissemination that occurs next.
9. `was-seed-disseminationWF` from `was_robot_suite` is kicked off by `was-dissemination` robot.  It has discrete robot steps that depend on various VMs / code-bases.


# Proposed Improvements

In order to improve robot reliability, we need to expose, monitor and document service APIs, dependencies, expectations.  And we need to do this in a sustainable way.

Our Ideas:
- [status monitoring](#monitoring-of-all-pieces-affecting-robot-processing)
- [documentation and testing](#documentation-and-testing-of-all-pieces-affecting-robot processing)
- [documentation of dependencies](#documentation-of-dependencies)
- [Data Validation](#data-validation)
- [Hard to learn details about a robot processing failure](#hard-to-learn-details-about-a-robot-processing-failure)
- [Bluepill is no longer maintained](#bluepill-is-no-longer-maintained)
- [Better info avail to end-users](#better-info-avail-to-end-users)

### Bluepill is no longer maintained

Bluepill is a gem providing simple process monitoring; the robots use it to help with monitoring "upness" status.

#### Action needed

convert all robots using bluepill to some other monitoring tool, e.g. `eye`


### Hard to learn details about a robot processing failure

Not sure how to surface more info about robot HTTP response exceptions that are actually dor-services-app or workflow-service-app issues.  Still less sure if the actual error is when the dor-services gem is executing.

#### Actions needed

* all robot exceptions should be reported to honeybadger.
* robot-master exceptions should be reported to honeybadger.

* dor-services-app exception reporting should provide as much useful context as possible
* workflow services app: ditto
* dor-services gem: ditto


### Data Validation

We have different data that comes into play:  existing APO objects, existing collection objects, new item objects, new collection objects, new APO objects ...

#### Actions needed

* data validation
  * thorough data validation (that can be run in batch mode, or at creation or update of such objects) of
    * APO objects
    * collection objects
  * appropriate data validation of objects from any service, including
    * hydrus
    * argo
    * was-registrar
    * gis / kurma (?)
    * revs
    * ...
* data remediation
  * way to fix APO and collection objects that no longer pass muster for processing needs.  (Note: currently done as one-offs by hand, and perhaps that is adequate, depending on requirements churn)


### Documentation of Dependencies
- How do we write accurate, useful documentation and keep it up to date?  
- Diagrams are often a great way to indicate dependencies across VMs / code bases

Ideas:
- okcomputer checks (how specific do we get?)


### Monitoring of all pieces affecting robot processing

Our new dev/ops group will be documenting what appropriate monitoring checks are, and which apps still need them, etc.

Some basics on what to monitor:
* is it running?
* can it reach its dependencies?
  Note that we need policy on whether, e.g. was-registrar should report if it can't get to dor-services-app, or if monitoring dor-services-app properly is enough.  We don't need alerts from 100 apps that dor-services-app is down, but if it's a network glitch, then it may just be unavail to was-registrar ...
* is it working correctly?
  This is often hard to test, particularly for robots.  Should we be auto-sending objects through the test infrastructure to make sure all the robots are working correctly?  How long should it wait for processing to be complete for each step?  Etc.
* failures should have clear actions on how to fix them.

### Documentation and Testing of all pieces affecting robot processing

Each service along the way should have a "documented" API.  We know that this type of documentation, separate from actual code, goes out of date quickly.  So we need to document with automated tests that break when the API changes.  We also need a way to code/document so the API can be exposed automagically and consumers can know all the requirements.

### Better info avail to end-users

- are there a lot of recent failures for a WF step?
- when was the last time the WF step executed without error?
- are the robots up?
- are MY robots up?
