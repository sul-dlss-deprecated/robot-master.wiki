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

* [assembly](https://github.com/sul-dlss/assembly) (for `assemblyWF`)
* [common-accessioning](https://github.com/sul-dlss/common-accessioning) (for `accessionWF`, `disseminationWF`)
* [etd-robots](https://github.com/sul-dlss/etd-robots) (for `etdSubmitWF`)
* [gis-robot-suite](https://github.com/sul-dlss/gis-robot-suite) (for `gisAssemblyWF`, `gisDeliveryWF`, and `gisDiscoveryWF`)
* [goobi-roobt](https://github.com/sul-dlss/goobi-robot) (for `goobiWF`)
* [item-release](https://github.com/sul-dlss/item-release) (for `releaseWF`)
* [preservation_robots](https://github.com/sul-dlss/preservation_robots) (for `sdr:preservationIngestWF`)
* [was_robot_suite](https://github.com/sul-dlss/was_robot_suite) (for `wasXxxWF`)

### Changing configuration for Robots

Note that at the time (Sept. 2018), only four of the robots use `shared_configs`: 

1. `common-accessioning`
1. `gis-robot-suite`
1. `preservation_robots`
1. `was_robot_suite`

To change the configuration of the **other** robots, you'll need to connect to a number of different boxes and touch files, including `sul-lyberservices-prod` and `sul-robots[1-5]-prod`. For each of these robots on each of these boxes where the robot's directory exists, look in the `shared/config/` for the robot's configuration (*e.g.*, Redis URL, workflow URL).

### Script to restart *all* robots

Use this script to restart *all* robots in the given `DEPLOY_ENV` (e.g., `stage`, or `prod`)

```sh
#!/bin/bash

BRANCH=master
DEPLOY_ENV=stage # or prod
ROBOT_SUITE="assembly common-accessioning gis-robot-suite item-release preservation_robots was_robot_suite etd-robots goobi-robot"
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
