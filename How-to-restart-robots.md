To restart the robots, run Capistrano on the robot-suite and environment that you want to restart. For example, for _common-accessioning_ robots in _production_ (other environments are `staging` or `test`, and `development`):

```
git clone https://github.com/sul-dlss/common-accessioning.git
cd common-accessioning
bundle install
bundle exec cap production deploy:restart
```


### Robot suite repos on github

You cannot restart all robots in an environment with a single command; you must restart the robots *per robot suite*.
Note that we have *several* robot suite repos, including:

* [assembly](https://github.com/sul-dlss/assembly) (e.g., `assemblyWF`)
* [common-accessioning](https://github.com/sul-dlss/common-accessioning) (e.g., `accessionWF`)
* [gis-robot-suite](https://github.com/sul-dlss/gis-robot-suite) (e.g., `gisAssemblyWF`, `gisDeliveryWF`, `gisDiscoveryWF`)
* [item-release](https://github.com/sul-dlss/item-release) (e.g., `releaseWF`)
* [was-crawl-dissemination](https://github.com/sul-dlss/was-crawl-dissemination) (e.g., `wasCrawlDisseminationWF`)
* [was-crawl-preassembly](https://github.com/sul-dlss/was-crawl-preassembly) (e.g., `wasCrawlPreassemblyWF`)
* [was-dissemination](https://github.com/sul-dlss/was-dissemination) (e.g., `wasDisseminationWF`)
* [was-seed-dissemination](https://github.com/sul-dlss/was-seed-dissemination) (e.g., `wasSeedDisseminationWF`)
* [was-seed-preassembly](https://github.com/sul-dlss/was-seed-preassembly) (e.g., `wasSeedPreassemblyWF`)