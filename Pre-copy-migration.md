## Prolog
This page is intended to instruct on how to perform a basic precopy migration. The source and test scripts are located in my home directory. Migration can only be done if the all of the network is setup properly.

## Console commands at the source
Migration is started by a command to the qemu console at the source node. To access the console, type cntl-alt 1 or 2.
In the console, type the following:

```
migrate -d tcp:<destination ip>:<port>
info migrate
```
The `info migrate` command will tell you the status of the migration thus far