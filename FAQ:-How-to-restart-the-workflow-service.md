**_Deprecated_**

As of April 2019, we have replaced the Java-based workflow service with a [Rails-based workflow service](https://github.com/sul-dlss/workflow-server-rails). To restart the new workflow service, use Capistrano like we do on our other Ruby projects:

```shell
$ cap stage deploy
$ cap prod deploy
```
