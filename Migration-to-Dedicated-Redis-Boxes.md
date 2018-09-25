# Introduction

In September 2018, all robot suites and `robot-master` (in all environments) were re-configured and re-deployed in order to use dedicated Redis boxes (`sul-robots-redis-{ENV}` instead of `sul-lyberservices-{ENV}`). This was done to reduce the load and the number of dependencies on the lyberservices boxes and to hand-off knowledge about working with robots from the Access team (cbeer in particular) to the Infrastructure team. The migration is documented here.

# Sequence

## Identify phases of work

The first phase (the only phase completed as of Sept. 2018) would include pointing all robot suites and `robot-master` at dedicated Redis boxes instead of `sul-lyberservices-{ENV}`. That is the work that is described here.

Future phase 2 work was also identified, including moving `robot-master` off `sul-lyberservices-{ENV}` to new boxes. (Note that the robot suites were already on their own boxes when this document was created.) This will require new Puppet work and will also require ensuring `robot-master` can still access the workflow table (in Oracle) via the workflow service HTTP endpoint (the Java codebase).

## Create new VMs for Redis in Puppet

1. https://github.com/sul-dlss/puppet/blob/production/hieradata/node/sul-robots-redis-dev.stanford.edu.eyaml
1. https://github.com/sul-dlss/puppet/blob/production/hieradata/node/sul-robots-redis-stage.stanford.edu.eyaml
1. https://github.com/sul-dlss/puppet/blob/production/hieradata/node/sul-robots-redis-prod.stanford.edu.eyaml

Each of these uses the [Redis profile in puppet](https://github.com/sul-dlss/puppet/blob/production/modules/profile/manifests/redis.pp), making sure they all share common configuration and monitoring.



