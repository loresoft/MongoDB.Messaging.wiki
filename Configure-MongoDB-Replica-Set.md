## Quick Steps to Create Replica Set

In order to use change notification via oplog, there must be a replica set configured.  The follow step will create a replica set for MongoDB

### Configuration

Configure via config file

    replication:
       oplogSizeMB: 100
       replSetName: rs0

### Initiate

Initiate the replica set from mongo shell

    rs.initiate()

### Verify

Verify the initial replica set configuration

    rs.conf()


[Full Documentation](https://docs.mongodb.com/manual/tutorial/deploy-replica-set/)