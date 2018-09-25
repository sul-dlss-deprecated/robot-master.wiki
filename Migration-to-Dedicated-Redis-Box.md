# Introduction

In September 2018, all robot suites and `robot-master` (in all environments) were re-configured and re-deployed in order to use dedicated Redis boxes (`sul-robots-redis-{ENV}` instead of `sul-lyberservices-{ENV}`). This was done to reduce the load and the number of dependencies on the lyberservices boxes and to hand-off knowledge about working with robots from the Access team (cbeer in particular) to the Infrastructure team. The migration is documented here.

# Sequence

## Create new VMs for Redis in Puppet

1. https://github.com/sul-dlss/puppet/blob/production/hieradata/node/sul-robots-redis-dev.stanford.edu.eyaml
1. https://github.com/sul-dlss/puppet/blob/production/hieradata/node/sul-robots-redis-stage.stanford.edu.eyaml
1. https://github.com/sul-dlss/puppet/blob/production/hieradata/node/sul-robots-redis-prod.stanford.edu.eyaml

Each of these uses the [Redis profile in puppet](https://github.com/sul-dlss/puppet/blob/production/modules/profile/manifests/redis.pp), making sure they all share common configuration and monitoring.



