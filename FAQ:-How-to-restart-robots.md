To restart the robots, run Capistrano on the robot-suite and environment that you want to restart. For example, for _common-accessioning_ robots in _production_ (other environments are `staging` or `test`, and `development`):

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

### Deploy:restart errors

```
no implicit conversion of false into Integer (TypeError)
```