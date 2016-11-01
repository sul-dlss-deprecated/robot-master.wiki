To restart the robots, run Capistrano on the robot-suite and environment that you want to restart. For example, for _common-accessioning_ robots in _production_ (other environments are `staging`, and `development`):

```
git clone https://github.com/sul-dlss/common-accessioning.git
cd common-accessioning
bundle install
bundle exec cap production deploy:restart
```

Then, check the Dashboard UI, on the RobotMaster tab, section 3 should list all of the robots that are currently running -- using the search box to filter by the workflow.

### Robot suite repos on github

You cannot restart all robots in an environment with a single command; you must restart the robots *per robot suite*.
Note that we have *several* robot suite repos, including:

* [assembly](https://github.com/sul-dlss/assembly) (for `assemblyWF`)
* [common-accessioning](https://github.com/sul-dlss/common-accessioning) (for `accessionWF`)
* [gis-robot-suite](https://github.com/sul-dlss/gis-robot-suite) (for `gisAssemblyWF`, `gisDeliveryWF`, and `gisDiscoveryWF`)
* [item-release](https://github.com/sul-dlss/item-release) (for `releaseWF`)
* [sdr-preservation-core](https://github.com/sul-dlss/sdr-preservation-core) (fro `sdrIngestWF`)
* [was-crawl-dissemination](https://github.com/sul-dlss/was-crawl-dissemination) (for `wasCrawlDisseminationWF`)
* [was-crawl-preassembly](https://github.com/sul-dlss/was-crawl-preassembly) (for `wasCrawlPreassemblyWF`)
* [was-dissemination](https://github.com/sul-dlss/was-dissemination) (for `wasDisseminationWF`)
* [was-seed-dissemination](https://github.com/sul-dlss/was-seed-dissemination) (for `wasSeedDisseminationWF`)
* [was-seed-preassembly](https://github.com/sul-dlss/was-seed-preassembly) (for `wasSeedPreassemblyWF`)

### Script to restart *all* robots

Use this script to restart *all* robots in the given `DEPLOY_ENVIRONMENT` (e.g., `development`, `staging`, or `production`)

```sh
#!/bin/bash -x

BRANCH=master
DEPLOY_ENVIRONMENT=staging

for ROBOT_SUITE in \
  assembly \
  common-accessioning \
  gis-robot-suite \
  item-release \
  sdr-preservation-core \
  was-crawl-dissemination \
  was-crawl-preassembly \
  was-dissemination \
  was-seed-dissemination \
  was-seed-preassembly \
  ; do
    test -d $ROBOT_SUITE || git clone https://github.com/sul-dlss/${ROBOT_SUITE}.git
    cd $ROBOT_SUITE
    git checkout $BRANCH
    git pull origin $BRANCH
    bundle install
    bundle exec cap $DEPLOY_ENVIRONMENT deploy:restart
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
ssh my-robot-machine-with-error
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

