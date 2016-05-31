To restart the robots, run Capistrano on the robot-suite and environment that you want to restart. For example, for common-accessioning robots in production:

```
git clone https://github.com/sul-dlss/common-accessioning.git
cd common-accessioning
cap production deploy:restart
```

Note that we have *several* robot suite repos, including:

* [assembly](https://github.com/sul-dlss/assembly)
* [common-accessioning](https://github.com/sul-dlss/common-accessioning)
* [gis-robot-suite](https://github.com/sul-dlss/gis-robot-suite)
* [item-release](https://github.com/sul-dlss/item-release)
* was-crawl-dissemination
* was-crawl-preassembly
* was-dissemination
* was-seed-dissemination
* was-seed-preassembly