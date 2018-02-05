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

### Things to keep in mind

Excessive dirtying of pages can make this process slow. There are a few parameters that can be tweaked to make this process happen faster. One thing is called "rate limiting". Rate limiting sets a limit on the number of pages sent over the network to limit network congestion. This limit operates irrespective of the dirtying rate. Auto-convergence can can also be tweaked.


## Post copy stuff
[use this page](https://wiki.qemu.org/Features/PostCopyLiveMigration)