To restart all the robot master processes in production, use Capistrano like so:

```
git clone https://github.com/sul-dlss/robot-master.git
cd robot-master
bundle install
bundle exec cap production deploy:restart
```

Then, check the Dashboard UI's RobotMaster tab, the last section, to see if the robot masters registered correctly. You should see an entry (row) for each workflow that RobotMaster is monitoring.