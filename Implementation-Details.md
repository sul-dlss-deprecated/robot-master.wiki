### Detailed Implementation Diagram

This detailed diagram shows our implementation architecture for the robots workflows. It's based on [Resque](https://github.com/resque/resque) -- a queue management system, which uses [Redis](http://redis.io), a NoSQL database, for its datastore.

The diagram shows how we implement the robot workflow on this platform. The key components are the Robot Master, the Robots (distributed across multiple machines), and the queues managed by Resque.

![](images/ResqueDLSS.jpg)