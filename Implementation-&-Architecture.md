**_Deprecated_**

This detailed diagram shows our implementation architecture for the robots workflows. It's based on [Resque](https://github.com/resque/resque) -- a queue management system, which uses [Redis](http://redis.io), a NoSQL database, for its datastore. Process management is implemented using the [Bluepill](https://github.com/bluepill-rb/bluepill) gem.

The diagram shows how we implement the robot workflow on this platform. The key components are the Robot Master, the Robots (distributed across multiple machines), the queues managed by Resque, and our Workflow Service database.

![](images/ResqueDLSS.jpg)

Note that the development of this platform happened in 2014 and the historical documentation is all on Consul. Here are a few links: [here](https://consul.stanford.edu/display/Jumbo/Workflows+and+Robots), [here](https://consul.stanford.edu/display/dlssdev/Resque+evaluation), and [here](https://consul.stanford.edu/display/Jumbo/Deploying+More+Robots).