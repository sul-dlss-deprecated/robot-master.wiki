To restart the robots, run Capistrano on the robot-suite and environment that you want to restart. For example, for `common-accessioning` robots in `production` (other environments are `staging`, and `development`):

```
git clone https://github.com/sul-dlss/common-accessioning.git
cd common-accessioning
bundle install
bundle exec cap production deploy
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
If `sdr-preservation-core` doesn't restart this way, Try [this way to restart](https://github.com/sul-dlss/sdr-preservation-core#safest-way-to-restart) on `sdr-services` (and you can ignore bluepill errors unless they occur when you boot the controller).

### `deploy:restart` errors

If you encounter errors like this during the `deploy:restart`:

```
bundle stderr: /home/lyberadmin/assembly/shared/bundle/ruby/2.2.0/gems/bluepill-0.1.1/lib/bluepill/system.rb:23:in `kill':
 no implicit conversion of false into Integer (TypeError)
```

you can use the following workaround:

```sh
ssh my-robot-machine-with-error # as app user, or then su - app_user
cd common-accessioning/current   # (or robot suite of your choice)
ROBOT_ENVIRONMENT=production bundle exec controller stop # ignore errors
ROBOT_ENVIRONMENT=production bundle exec controller quit # ignore errors
ps auxgw | grep bluepilld # kill any of these processes if they're still around
rm -rf run/bluepill
ROBOT_ENVIRONMENT=production bundle exec controller boot
```

then try the `deploy:restart` again.

If you see errors like this:

```
Error: There are no running bluepill daemons.
To start a bluepill daemon, use: bluepill load <config file>
```

you can ignore them as long as they don't happen during the `controller boot` command.

