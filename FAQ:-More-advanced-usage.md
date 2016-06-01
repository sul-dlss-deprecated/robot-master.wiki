### Manually restarting robots on a single machine

If you need to restart robots on a single machine only, you can do that in the deployed folder using the following commands (which use _common-accessioning_ in _production_ as an example):

```
ssh my-robot-machine
cd common-accessioning/current
ROBOT_ENVIRONMENT=production bundle exec controller stop
ROBOT_ENVIRONMENT=production bundle exec controller quit
ROBOT_ENVIRONMENT=production bundle exec controller boot
```

### Checking whether robots are running

**Option 1**: Check the Dashboard UI on the "RobotMaster" tab. The third section shows which robots are running per machine, per workflow -- it'll read "N Registered Robots" where N is usually a 100 or more. To check whether the robots are actually doing work (i.e., processing jobs), the second section shows which robots are doing work at that moment -- you'll need to reload the page to see them change as this is a real-time table. Lastly, the first section shows the job queues that hold the work to be done by the robots.

**Option 2**: On a single machine, you can execute the following (which uses _common-accessioning_ in _production_ as an example):

```
ssh my-robot-machine
cd common-accessioning/current
ROBOT_ENVIRONMENT=production bundle exec controller status
```

### Resetting the Registered RobotMasters data

Sometimes [an issue](https://github.com/sul-dlss/robot-master/issues/70) happens where the Registered Robots data in the dashboard is incorrect. When this happens, it will show robot master processes that are dead.

To correct this problem, you need to (a) stop robot master, (b) delete the data in the Redis database, and (c) start robot master. You can do this via the following commands (using _production_ as an example)

```
ssh sul-lyberservices-prod
cd robot-master/current
ROBOT_ENVIRONMENT=production bundle exec controller stop
redis-cli
redis> del resque:production:robot-masters:running
redis> quit
ROBOT_ENVIRONMENT=production bundle exec controller start
```
