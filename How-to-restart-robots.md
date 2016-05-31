To restart the robots, run Capistrano on the robot-suite and environment that you want to restart. For example, for common-accessioning robots in production:

```
git clone https://github.com/sul-dlss/common-accessioning.git
cd common-accessioning
cap production deploy:restart
```

Other environments are `staging` or `test`, and `development`. Note that we have *several* robot suite repos, including:

* [assembly](https://github.com/sul-dlss/assembly) (e.g., `assemblyWF`)
* [common-accessioning](https://github.com/sul-dlss/common-accessioning) (e.g., `accessionWF`)
* [gis-robot-suite](https://github.com/sul-dlss/gis-robot-suite) (e.g., `gisAssemblyWF`, `gisDeliveryWF`, `gisDiscoveryWF`)
* [item-release](https://github.com/sul-dlss/item-release) (e.g., `releaseWF`)
* [was-crawl-dissemination](https://github.com/sul-dlss/was-crawl-dissemination) (e.g., `wasCrawlDisseminationWF`)
* [was-crawl-preassembly](https://github.com/sul-dlss/was-crawl-preassembly) (e.g., `wasCrawlPreassemblyWF`)
* [was-dissemination](https://github.com/sul-dlss/was-dissemination) (e.g., `wasDisseminationWF`)
* [was-seed-dissemination](https://github.com/sul-dlss/was-seed-dissemination) (e.g., `wasSeedDisseminationWF`)
* [was-seed-preassembly](https://github.com/sul-dlss/was-seed-preassembly) (e.g., `wasSeedPreassemblyWF`)