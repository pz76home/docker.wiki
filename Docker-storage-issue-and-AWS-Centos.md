I had root partition setup as a non lvm xfs EBS volume.

Containers were not starting up properly. 

I had to change the storage type from overlay2 to devicemapper in /etc/sysconfig/docker-storage

`DOCKER_STORAGE_OPTIONS="--storage-driver devicemapper "`

Then restart the docker service.

Note that overlay2 driver seems to work OK for lvm root partitions on locally hosted Centos systems.

