To restart all the robot master processes in production, use Capistrano like so:

```
git clone https://github.com/sul-dlss/robot-master.git
cd robot-master
bundle install
bundle exec cap production deploy:restart
```