## Quick Steps to Create Replica Set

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