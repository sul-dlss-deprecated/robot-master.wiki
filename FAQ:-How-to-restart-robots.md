# NOTE

DEPRECATED: This repository and its documentation has been deprecated.

See instead https://github.com/sul-dlss/common-accessioning/blob/master/README.md and https://github.com/sul-dlss/DevOpsDocs/blob/master/projects/sul-robots/operations-concerns.md 

## Archived Content

To restart the robots, run Capistrano on the robot-suite and environment that you want to restart. For example, for `common-accessioning` robots in `production` (other environments are `staging`, and `development`):

```
git clone https://github.com/sul-dlss/common-accessioning.git
cd common-accessioning
bundle install
bundle exec cap prod deploy
```

Then, check the Dashboard UI, on the RobotMaster tab, section 3 should list all of the robots that are currently running -- using the search box to filter by the workflow.

### Robot suite repos on GitHub

You cannot restart all robots in an environment with a single command; you must restart the robots *per robot suite*.
Note that we have *several* robot suite repos, including:


* [common-accessioning](https://github.com/sul-dlss/common-accessioning) (for `accessionWF`, `disseminationWF`, `assemblyWF`, `etdSubmitWF`, `goobiWF`,`releaseWF`)
* [gis-robot-suite](https://github.com/sul-dlss/gis-robot-suite) (for `gisAssemblyWF`, `gisDeliveryWF`, and `gisDiscoveryWF`)
* [preservation_robots](https://github.com/sul-dlss/preservation_robots) (for `sdr:preservationIngestWF`)
* [was_robot_suite](https://github.com/sul-dlss/was_robot_suite) (for `wasXxxWF`)

### Changing configuration for Robots

use `shared_configs`: 

### Script to restart *all* robots

Use this script to restart *all* robots in the given `DEPLOY_ENV` (e.g., `stage`, or `prod`)

```sh
#!/bin/bash

BRANCH=master
DEPLOY_ENV=stage # or prod
ROBOT_SUITE="common-accessioning gis-robot-suite preservation_robots was_robot_suite"
RUBY_VERSION=2.5.3

for robot in $ROBOT_SUITE; do
    test -d $robot || git clone https://github.com/sul-dlss/${robot}.git
    cd $robot
    git checkout $BRANCH
    git pull origin $BRANCH
    echo $RUBY_VERSION > .ruby-version
    echo $robot > .ruby-gemset
    cd .
    gem install bundler
    bundle install
    bundle exec cap $DEPLOY_ENV deploy
    cd ..
done
```
