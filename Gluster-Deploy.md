###Motivation

A tool to deploy GlusterFS - from setting up backend to creating volumes and mounting it. This tool also configures the volume with any needed settings like tuning to a particular profile or setting some volume options etc.

###Contents:

1. Setting up backends:
   1. [Physical Volumes](https://github.com/nandajavarma/gluster-deploy/wiki/Physical-Volumes)
   2. [Volume Groups](https://github.com/nandajavarma/gluster-deploy/wiki/Volume-Groups)
   3. Logical Volumes
   4. tuned-adm
2. Setting up Gluster Volume
   1. Peer management
   2. Volume management
   3. Mounting the client
3. GlusterFS protocol specific setups
   1. NFS Ganesha setup
   2. CIFS setup
4. Other usecases
   1. Snapshot
   2. Geo-replication