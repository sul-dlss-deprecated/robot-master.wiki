# NOTE

DEPRECATED:  This repository and its documentation has been deprecated.

## Archived Content

To restart all the robot master processes in production, use Capistrano like so:

```
git clone https://github.com/sul-dlss/robot-master.git
cd robot-master
bundle install
bundle exec cap prod deploy
```

(Note that for the Capistrano command to succeed, your sunetid needs to be represented in the app user's `k5login` file. If it isn't, the manual method below should work for you instead.)

Then, check the Dashboard UI's RobotMaster tab, to see if the robot masters registered correctly. You should see an entry (row) for each workflow that RobotMaster is monitoring.

### Changing configuration

Note that as of Sept. 2018, `robot-master` is not in `shared_configs`. To change its configuration, connect to sul-lyberservices-prod and look in the `robot-master/shared/config/` directory. (For instance, Redis connection information is in both `robot-master/shared/config.ru` and `robot-master/shared/config/environments/production.rb`.)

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