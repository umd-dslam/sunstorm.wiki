This guide shows how to run the transaction server with multi-region Neon using an example with 2 regions set up on the same local machine.
# Start multi-region Neon

## Set up the environment
Clone the [Neon (formerly known as "zenith") database repo](https://github.com/poojanilangekar/zenith), checkout the `remotexact` branch, then build it with `make`.

For convenience, create an alias to the `target/debug/neon_local` binary:
```
alias neon=<path to neon>/target/debug/neon_local
```

Create an empty directory somewhere to store the databases. Create a bash script called `env` with the following content. Remember to replace `<path-to-neon>` to the absolute path to the root of the Neon repo.
```bash
NEON_PATH=<path-to-neon>
export POSTGRES_DISTRIB_DIR=$NEON_PATH/tmp_install
alias neon=$NEON_PATH/target/debug/neon_local
```

Run `source env` to export the environment variable and create the convenient alias.

Copy [this script](https://gist.github.com/ctring/8de2fd146b6715e462ba953c2c5c8ba1) into a file called `clone-neon.py`, then install the `toml` python package:
```
pip3 install toml
```

## Bootstrap the database
### Set up the bootstrapping database

Create a directory called `r1` and change to it, then initialize a database and start Neon:
```bash
neon init
neon start
```

Start a postgres instance on the `main` branch
```bash
neon pg start main
```

Connect to the newly created postgres instance and set up the tables. This is the only time you can issue any DDL statements. Ignore the warning about failure to connect to the transaction server.

For example, here we're creating tables `t1` and `t2`:
```sql
create table t1(k int);
create table t2(k int);
```

Set the region of `t1` to region 1 and region `t2` to region 2.
```sql
update pg_class set relregion = 1 where relname = 't1';
update pg_class set relregion = 2 where relname = 't2';
```

**NOTE**: Region ids are numbered starting from 1. The region id 0 is reserved for the "global region".

### Clone the bootstrapping database
Create a new timeline for each region
```bash
neon timeline branch --branch-name r1
neon timeline branch --branch-name r2
```

Stop all Neon processes
```
neon stop
```

Create a new directory called `r2` then run the `clone-neon` script above to create another copy of the database for other regions:
```bash
$ python3 clone-neon.py r1 r2
08-21 15:52:51  INFO - Found '.neon' in 'r1/'
08-21 15:52:52  INFO - Cloned '.neon' to 'r2/'
08-21 15:52:52  INFO - Updated 'pageserver.toml/listen_http_addr':      127.0.0.1:9898 => 127.0.0.1:9899
08-21 15:52:52  INFO - Updated 'pageserver.toml/listen_pg_addr':        127.0.0.1:64000 => 127.0.0.1:64001
08-21 15:52:52  INFO - Updated 'config/pageserver.listen_http_addr':    127.0.0.1:9898 => 127.0.0.1:9899
08-21 15:52:52  INFO - Updated 'config/pageserver.listen_pg_addr':      127.0.0.1:64000 => 127.0.0.1:64001
08-21 15:52:52  INFO - Updated 'config/safekeepers.http_port':  7676 => 7677
08-21 15:52:52  INFO - Updated 'config/safekeepers.pg_port':    5454 => 5455
08-21 15:52:52  INFO - Renamed 'safekeepers/sk1' to 'safekeepers/sk2'
```
**NOTE**: If you have more than 2 regions, use different number for the `-o` argument of the `clone-neon` script. This argument is used for offsetting the port numbers so that they do not collide when running on the same machine. For deployment on multiple machines, use the `-n` argument instead to set different hostnames.

## Start the regions
Change to `r1` directory and start Neon with multi-region mode there. The following commands eventually start a postgres instance on the r1 timeline in multi-region mode
```bash
neon start
neon pg start r1 --regions r1,r2 --branch-name r1 --port 55433
```
Change to `r2` and do the same thing, with the arguments switched to `r2`
```bash
neon start
neon pg start r2 --regions r1,r2 --branch-name r2 --port 55434
```

# Start the transaction servers
```bash
target/debug/xactserver --connect-pg 127.0.0.1:55433 --node-id 0 --nodes 127.0.0.1:23000,127.0.0.1:23001
```
```bash
target/debug/xactserver --connect-pg 127.0.0.1:55434 --listen-pg 127.0.0.1:10001 --node-id 1 --nodes 127.0.0.1:23000,127.0.0.1:23001
```
