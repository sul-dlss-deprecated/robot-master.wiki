### Manually restarting robots on a single machine

If you need to restart robots on a single machine only, you can do that in the deployed folder using the following commands (which use `common-accessioning` in `production` as an example):

```
ssh my-robot-machine
cd common-accessioning/current
ROBOT_ENVIRONMENT=production bundle exec controller stop
ROBOT_ENVIRONMENT=production bundle exec controller quit
ROBOT_ENVIRONMENT=production bundle exec controller boot
```