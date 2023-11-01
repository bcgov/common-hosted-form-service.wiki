[Home](.) > [Developer](Developer) > [DevOps](DevOps) > **Database Troubleshooting**
***

CHEFS uses the PostgreSQL database with high availability provided by Patroni. As CHEFS users increase the database grows both in size and the number of queries that it has to process. The queries must be very efficient, otherwise they will become a bottleneck, the load on the database will grow until it reaches the CPU limit, and then API calls will begin to fail.

## Basic Monitoring (TODO)

## Using `pg_stat_statements`

1. Open a terminal for one of the database pods.
1. The containers are stripped down, so temporarily install an editor:
    1. `export EDITOR=/tmp/vi`
    1. `curl https://busybox.net/downloads/binaries/1.35.0-x86_64-linux-musl/busybox --output $EDITOR`
    1. `chmod 700 $EDITOR`
1. Run `patronictl edit-config` and add `shared_preload_libraries: pg_stat_statements` under `parameters`. This changes the file `/home/postgres/pgdata/pgroot/data/patroni.dynamic.json`, and then updates `/home/postgres/pgdata/pgroot/data/postgresql.conf`
1. Delete the editor: `rm $EDITOR`
1. Run `patronictl restart` 
