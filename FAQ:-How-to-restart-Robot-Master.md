To restart all the robot master processes in production, use Capistrano like so:

```
git clone https://github.com/sul-dlss/robot-master.git
cd robot-master
bundle install
bundle exec cap production deploy:restart
```

Then, check the Dashboard UI's RobotMaster tab, the last section, to see if the robot masters registered correctly. You should see an entry (row) for each workflow that RobotMaster is monitoring.

### Manually

To stop the robot masters in production:

```
ssh lyberservices-prod
cd robot-master/current
ROBOT_ENVIRONMENT=production bundle exec controller stop
```

To start the robot masters in production:

```
ssh lyberservices-prod
cd robot-master/current
ROBOT_ENVIRONMENT=production bundle exec controller start
```

### Debugging

Use `ps auxgw | grep robot-master` to verify that they are actually running. If they are not a `deploy:restart` should fix it. If it does not, then check that `bluepilld: robot-master` is running and if not, you may need to `rm -rf run/bluepill`.