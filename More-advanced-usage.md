If you need to restart robots on a single machine only, you can use the following (using `common-accessioning` as an example):

```
ssh my-robot-machine
cd common-accessioning/current
bundle exec controller stop
bundle exec controller quit
bundle exec controller boot
```