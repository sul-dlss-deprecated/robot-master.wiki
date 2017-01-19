[Good documentation and testing](Good-documentation-and-testing-of-all-pieces-affecting-robot processing)
[Hard to learn details about a robot processing failure](Hard-to-learn-details-about-a-robot-processing-failure)
[Bluepill is no longer maintained](#Bluepill-is-no-longer-maintained)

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


### Dirty Data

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


### Clear documentation of dependencies


### Good monitoring of all pieces affecting robot processing

Our new dev/ops group will be documenting what appropriate monitoring checks are, and which apps still need them, etc.

Some basics on what to monitor:
* is it running?
* can it reach its dependencies?
  Note that we need policy on whether, e.g. was-registrar should report if it can't get to dor-services-app, or if monitoring dor-services-app properly is enough.  We don't need alerts from 100 apps that dor-services-app is down, but if it's a network glitch, then it may just be unavail to was-registrar ...
* is it working correctly?
  This is often hard to test, particularly for robots.  Should we be auto-sending objects through the test infrastructure to make sure all the robots are working correctly?  How long should it wait for processing to be complete for each step?  Etc.
* failures should have clear actions on how to fix them.

### Good documentation and testing of all pieces affecting robot processing

Each service along the way should have a "documented" API.  We know that this type of documentation, separate from actual code, goes out of date quickly.  So we need to document with automated tests that break when the API changes.  We also need a way to code/document so the API can be exposed automagically and consumers can know all the requirements.