To restart the robots, run Capistrano on the robot-suite and environment that you want to restart. For example, for common-accessioning robots in production:

```
git clone https://github.com/sul-dlss/common-accessioning.git
cd common-accessioning
cap production deploy:restart
```