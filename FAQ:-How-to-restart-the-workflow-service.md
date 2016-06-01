You need to restart tomcat (the Java application environment):

```
ssh sul-lyberservices-ENV
sudo service tomcat6 restart
```

Then, review the log output, use:

```
cd apps/workflow/home/logs
less wfservice.log
```