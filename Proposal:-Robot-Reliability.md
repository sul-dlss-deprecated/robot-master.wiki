**_Deprecated_**

# The Problem

The "robots" are a system of workflow tools and pipelines. We have various operational challenges managing the system and this document outlines some potential improvements.

- Robots that were previously working, stop working ... seemingly without any changes to the robots themselves.
- Robots that stop working, do so silently and don't trigger monitoring alerts
- When they do stop working, the errors are logged in the workflow database and in log files, which usually requires a developer to intervene
- Robots are deployed artifacts on VMs and are not restarted automatically in even of a reboot

## Suggestion

To improve robot reliability, we need to expose, monitor and document service APIs, dependencies, and expectations for each of the "moving parts" (we have many).  And we need to do this in a sustainable way.

## Current Monitoring

We monitor whether the resque listeners are running for all of the robots in the suite. Specifically, we monitor robots with a controller command that logs an ‘OK’ if the resque processes are up, and an ‘ERROR’ if the resque process for any robot listed in the controller is down. Nagios then checks for that OK in the log file and alerts if it finds an ERROR. Note that this monitors that the resque processes are running, but does not indicate whether the robots are actually working.

## Example of interactions

There are a lot of different code-bases and VMs involved.  Each of these may have a problem, or the problem may be one of communication between code-bases or VMs (e.g. the API changed).

For example, here is a sketch, in list form, of how a web archiving Seed object (there are both seed and crawl items in Web Archiving) is processed -- there's about a **dozen moving parts**:

1. person creates `.tsv` file in correct format with correct metadata
2. `was-registrar` rails app is used to upload `.tsv` file and then "register" the Seed.
3. `was-registrar` calls `dor-services-app` to register the Seed object and get a (newly minted from suri) druid back (via a web service _API_!)
4. `dor-services-app`, using the `dor-services` gem, calls the `workflow` (java) web service API to start a workflow (e.g., `wasSeedPreassemblyWF`)
5. `robot-master` gets info from `workflow` database to add jobs to `resque` queues in the `redis` database
6. `wasSeedPreassemblyWF` (from `was_robot_suite`) is kicked off by its resque listener process.  It has a number of discrete robot steps that depend on various VMs / code-bases.
7. `accessioningWF` (from `common-accessioning`) is kicked off by last step of `wasSeedPreassemblyWF`.  It has a number of discrete robot steps that depend on various VMs / code-bases.
8. `wasDisseminationWF` (from `was_robot_suite`) is kicked off by last step of `accessionWF`.  It has a single robot which determines the was-specific flavor of dissemination that occurs next.
9. `wasSeedDisseminationWF` (from `was_robot_suite`) is kicked off by `wasDisseminationWF` robot.  It has discrete robot steps that depend on various VMs / code-bases.

In total for this example, we have at least 9 separate systems/codebases involved:

1. `was-registrar` application
1. `was_robot_suite` robots
1. `dor-services-app` application
1. `dor-services` gem
1. `suri` druid minting application
1. `workflow` application in Oracle database
1. `robot-master` application
1. `Resque` queues in `Redis` database
1. `common-accessioning` robots

# Proposed Improvements

Short-term:
- [Bluepill is no longer maintained](#bluepill-is-no-longer-maintained)
- [Documentation of dependencies](#documentation-of-dependencies)
- [Hard to learn details about a robot processing failure](#hard-to-learn-details-about-a-robot-processing-failure)

Long-term:
- [Status monitoring](#monitoring-of-all-pieces-affecting-robot-processing)
- [Documentation and testing](#documentation-and-testing-of-all-pieces-affecting-robot processing)
- [Data validation](#data-validation)
- [Poor test coverage](#poor-test-coverage)
- [Better info avail to end-users](#better-info-avail-to-end-users)

# Short-term

## Bluepill is no longer maintained

Bluepill is a gem providing simple process monitoring; the robots use it to help with monitoring "upness" status. It is invoked through the `robot-controller` gem.

#### Action needed

1. Convert `robot-controller` from bluepill to some other process monitoring tool, e.g. `eye`. See https://github.com/sul-dlss/robot-controller/issues/36.
1. Upgrade all robots suites and robot-master to new robot-controller.

## Documentation of Dependencies

- How do we write accurate, useful documentation and keep it up to date?
- Diagrams are often a great way to indicate dependencies across VMs / code bases, but the existing diagrams we have are confusing and out-dated.

#### Action needed

1. Implement OkComputer (or similar) checks to surface dependencies
2. Update documentation on robot infrastructure. See https://github.com/sul-dlss/robot-master/wiki

## Hard to learn details about a robot processing failure

When processing fails, errors are logged in log files and stored in the workflow database. There's no tooling or consistency to mitigate the costs of tracking down errors.

#### Action needed

1. Send all robot exceptions to honeybadger
  1. all robot suites (common-accessioning, was_robot_suite, etc.)
  1. robot-master
1. Provide as much useful context as possible in exception reporting:
  1. dor-services-app
  1. workflow services app
  1. dor-services gem

#### Open issues

Not sure how to surface more info about robot HTTP response exceptions that are actually dor-services-app or workflow-service-app issues.  Still less sure if the actual error is when the dor-services gem is executing. Also, do we want to consider **all** exceptions, including those errors sent to the workflow database?

# Long-term

## Monitoring of all pieces affecting robot processing

We need comprehensive monitoring for the systems on which the robots depend.

#### Action needed

Our new dev/ops group will be documenting what appropriate monitoring checks are, and which apps still need them, etc.

#### Open issues

Some basics on what to monitor:
* is it running?
* can it reach its dependencies?
  Note that we need policy on whether, e.g. was-registrar should report if it can't get to dor-services-app, or if monitoring dor-services-app properly is enough.  We don't need alerts from 100 apps that dor-services-app is down, but if it's a network glitch, then it may just be unavail to was-registrar ...
* is it working correctly?
  This is often hard to test, particularly for robots.  Should we be auto-sending objects through the test infrastructure to make sure all the robots are working correctly?  How long should it wait for processing to be complete for each step?  Etc.
* failures should have clear actions on how to fix them.

## Data validation

We have different data that comes into play but we have a lack of testing fixtures for them:

- existing APO objects
- existing collection objects
- new item objects
- new collection objects
- new APO objects
- and more...

#### Action needed

1. Implement a set of fixutre objects that are sufficient to do testing in stage environment.
1. Provide production-quality (or lack thereof) data for testing environment.

#### Open issues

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

## Documentation and Testing of all pieces affecting robot processing

Each service along the way should have a "documented" API.  We know that this type of documentation, separate from actual code, goes out of date quickly.  So we need to document with automated tests that break when the API changes.  We also need a way to code/document so the API can be exposed automagically and consumers can know all the requirements.

#### Action needed

1. Identify all the APIs we want to document
1. Identify documentation tooling

## Poor test coverage

None of our robot suites have adequate test coverage.

## Better info avail to end-users

Assessing the state of robot processing is an exercise in varied queries in Argo and command-line and log-trolling steps. We need to provide better reporting mechanisms to assess the state of the workflow system.

For example:

- are there a lot of recent failures for a WF step?
- when was the last time the WF step executed without error?
- are the robots up?
- are MY robots up?
