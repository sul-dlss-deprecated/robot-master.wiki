**_Deprecated_**

### 
Manually restarting robots on a single machine

If you need to restart robots on a single machine only, you can do that in the deployed folder using the following commands (which use _common-accessioning_ in _production_ as an example):

```
ssh my-robot-machine
cd common-accessioning/current
ROBOT_ENVIRONMENT=production bundle exec controller stop
ROBOT_ENVIRONMENT=production bundle exec controller quit
ROBOT_ENVIRONMENT=production bundle exec controller boot
```

Note that the `controller` command is provided by the [robot-controller](https://github.com/sul-dlss/robot-controller) gem which is used by robot-master and all the robot suites.

### Checking whether robots are running

**Best Option**: Check the [Dashboard UI](https://github.com/sul-dlss/robot-master/wiki/FAQ:-How-to-use-the-dashboard) on the "RobotMaster" tab. You should see "N Registered Robots" where N is usually a 100 or more.

**Fallback Option**: On a single machine, you can execute the following (which uses _common-accessioning_ in _production_ as an example):

```
ssh sul-robots1-prod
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
redis-cli del resque:production:robot-master:running
ROBOT_ENVIRONMENT=production bundle exec controller start
```

### Deregister Stale Workers

For example, on the -test systems, the following deregistered a stale SDR-PC worker.

```
ssh sul-lyberservices-test
cd robot-master/current
ROBOT_ENVIRONMENT=test bundle exec rake console
```

Then in the ruby console, try to locate the worker and deregister it, e.g.
```ruby
sdr_test_workers = Resque.workers.select {|w| w.id.include? 'sdr-services-test.stanford.edu' }
w = sdr_test_workers.find {|w| w.id.include? 'sdr-services-test.stanford.edu:2256' }
w.unregister_worker
w.unregister_signal_handlers
```


### Sweeping failed jobs

Jobs that have been enqueued for a long time are presumed to have died. The `bin/robot-sweeper` task runs from cron to periodically re-enqueue jobs that have been sitting in the "enqueued" state for too long (i.e., many hours).

To run the robot-sweeper manually:

```
ssh sul-lyberservices-prod
cd robot-master/current
bundle exec bin/robot-sweeper --environment=production
```

### What are "Lanes"? How are we using them in production?

Lanes are meant to be priority queues, so that we can prioritize accessioning items by category. Currently (as of 1/11/17) in production, we have 4 lanes:

- default
- P (priority???)
- S (SDR???)

Then, robot VMs have dedicated robots for one or more of these lanes:

- robots1: default only
- robots2: S, then default
- robots3: default only
- robots4: P only
- robots5: default only
- kurma (GIS): default only
- sdr-services: S, then P, then default
- was (Web Archiving): default

