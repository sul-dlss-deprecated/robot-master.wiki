If you need to restart robots on a single machine only, you can do that in the deployed folder using the following commands (which use `common-accessioning` as an example):

```
ssh my-robot-machine
cd common-accessioning/current
bundle exec controller stop
bundle exec controller quit
bundle exec controller boot
```