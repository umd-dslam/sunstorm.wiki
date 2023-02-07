The following instructions require [neon (formerly known as "zenith")](https://github.com/DSLAM-UMD/neon) with `remotexact` branch checked out.

# Single-region neon
## Start the transaction server
Use `RUST_LOG` to set the log level. Use `debug` level here to show the read/write set.
```bash
RUST_LOG=debug target/debug/xactserver
```

## Start neon
In the root of neon repo, initialize and run neon:
```bash
target/debug/neon_local init
target/debug/neon_local start
target/debug/neon_local tenant create --set-default
target/debug/neon_local pg start main
```

## Example queries
Connect to postgres with `psql`:
```bash
pg_install/v14/bin/psql -h127.0.0.1 -p55432 -U cloud_admin postgres
```

**NOTE**: Currently, it is required that the transaction server is running when you start `psql`, so if the transaction server stops while `psql` is still running, exit `psql`, restart the transaction server, then enter `psql` again.

While running the following queries, observe the log output of the transaction server to see the read/write sets extracted from the transactions. The read/write sets are also printed in the log of postgres located in `<root-of-neon-repo>/.neon/pgdatadirs/tenants/<tenant-id>/main`.

Create a table and insert some values
```sql
CREATE TABLE tbl(a INT PRIMARY KEY, b INT);
INSERT INTO tbl VALUES (1, 10);
INSERT INTO tbl VALUES (2, 20);
INSERT INTO tbl VALUES (3, 30);
```

Do a table scan
```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT * FROM tbl;
COMMIT;
```

Do an index scan
```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT * FROM tbl WHERE a = 1;
COMMIT;
```

Do the above queries in the same transaction:
```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT * FROM tbl;
SELECT * FROM tbl WHERE a = 1;
COMMIT;
```

**NOTE**: We need to set the isolation level to `serializable` because we embed the read/write set collection code inside the SSI predicate lock functions, which are only activated at `serializable` level.

# Multi-region neon

## Set up the environment
Create an empty directory somewhere to store the databases. Create a bash script called `env` with the following content. Remember to replace `<path-to-neon>` with the absolute path to the root of the neon repo.
```bash
NEON_PATH=<path-to-neon>
export POSTGRES_DISTRIB_DIR=$NEON_PATH/pg_install/v14
alias neon=$NEON_PATH/target/debug/neon_local
```

Run `source env` to export the environment variable and create the convenient alias.


## Bootstrap the database
### Set up the bootstrapping database

Create a directory called `r1` and change to it, then initialize a database and start neon:
```bash
neon init
neon start
neon tenant create --set-default
```

Start a postgres instance on the `main` branch
```bash
neon pg start main
```

Connect to the newly created postgres instance and set up the tables. This is the only time you can issue any DDL statements. Ignore the warning about failure to connect to the transaction server.

For example, here we're creating table `measurement` partitioned by the `logdate` column with 2 partitions `measurement_2021` and `measurement_2022`, then assign 2 different regions for the 2 partitions:
```sql
CREATE EXTENSION remotexact;
CREATE TABLE measurement (logdate DATE PRIMARY KEY, value INT) PARTITION BY RANGE (logdate);
CREATE TABLE measurement_y2021 PARTITION OF measurement FOR VALUES FROM ('2021-01-01') TO ('2022-01-01');
CREATE TABLE measurement_y2022 PARTITION OF measurement FOR VALUES FROM ('2022-01-01') TO ('2023-01-01');
UPDATE pg_class SET relregion = 1 WHERE relname = 'measurement_y2021';
UPDATE pg_class SET relregion = 1 WHERE relname = 'measurement_y2021_pkey';
UPDATE pg_class SET relregion = 2 WHERE relname = 'measurement_y2022';
UPDATE pg_class SET relregion = 2 WHERE relname = 'measurement_y2022_pkey';
```

**NOTE**: Region ids are numbered starting from 1. The region id 0 is reserved for the "global region".

### Clone the bootstrapping database
Create a new timeline for each region
```bash
neon timeline branch --branch-name r1 --region-id 1
neon timeline branch --branch-name r2 --region-id 2
```

Stop all neon processes
```
neon stop
```

Create a new directory called `r2` then run the `clone-neon` script in this repo to create another copy of the database for other regions (you may need to install the python package toml to run the script):
```bash
$ python3 clone-neon.py r1 r2
08-21 19:58:24  INFO - Found '.neon' in 'n1/'
08-21 19:58:25  INFO - Cloned '.neon' to 'n2/'
08-21 19:58:25  INFO - Updated 'pageserver.toml/listen_http_addr':      127.0.0.1:9898 => 127.0.0.1:9899
08-21 19:58:25  INFO - Updated 'pageserver.toml/listen_pg_addr':        127.0.0.1:64000 => 127.0.0.1:64001
08-21 19:58:25  INFO - Updated 'config/pageserver.listen_http_addr':    127.0.0.1:9898 => 127.0.0.1:9899
08-21 19:58:25  INFO - Updated 'config/pageserver.listen_pg_addr':      127.0.0.1:64000 => 127.0.0.1:64001
08-21 19:58:25  INFO - Updated 'config/xactserver.listen_pg_addr':      127.0.0.1:10000 => 127.0.0.1:10001
08-21 19:58:25  INFO - Updated 'config/safekeepers.http_port':  7676 => 7677
08-21 19:58:25  INFO - Updated 'config/safekeepers.pg_port':    5454 => 5455
08-21 19:58:25  INFO - Renamed 'safekeepers/sk1' to 'safekeepers/sk2'
```
As can be seen in this log, in addition to cloning the database, this tool also changes the port numbers in the config so that the 2 copies of neon do not collide with each other when running on the same machine.

**NOTE**: If you have more than 2 regions, use different number for the `-o` argument of the `clone-neon` script. This argument is used for offsetting the port numbers so that they do not collide when running on the same machine. For deployment on multiple machines, use the `-n` argument instead to set different hostnames.

**NOTE** Currently, this setup only works when both instances are hosted on the same machine. This is because instances share the etcd to discover the safekeeper. To use the current setup on two independent machines, the neon_local script needs to be configured to share the same etcd instance. 

## Start multi-region neon
Change to `r1` directory and start neon with multi-region mode there. The following commands eventually start a postgres instance on the r1 timeline in multi-region mode
```bash
neon start
neon pg create r1 --branch-name r1 --port 55433
neon pg start r1
```
Change to `r2` and do the same thing, with the arguments switched to `r2`
```bash
neon start
neon pg create r2 --branch-name r2 --port 55434
neon pg start r2
```

## Start the transaction servers
In the transaction server repo

```bash
RUST_LOG=debug target/debug/xactserver \
  --connect-pg postgresql://cloud_admin@localhost:55433/postgres \
  --listen-pg 127.0.0.1:10000 \
  --node-id 1 \
  --nodes http://localhost:23000,http://localhost:23001
```
```bash
RUST_LOG=debug target/debug/xactserver \
  --connect-pg postgresql://cloud_admin@localhost:55434/postgres \
  --listen-pg 127.0.0.1:10001 \
  --node-id 2 \
  --nodes http://localhost:23000,http://localhost:23001
```
## Example multi-region transactions
```sql
INSERT INTO measurement VALUES
(date '2021-01-01', 10),
(date '2021-02-10', 20),
(date '2021-03-03', 30),
(date '2022-01-05', 40),
(date '2022-02-15', 50),
(date '2022-03-06', 60);
```

```sql
UPDATE measurement SET value = 100 WHERE EXTRACT(MONTH FROM logdate) = 2;
```

```sql
DELETE FROM measurement WHERE value = 100;
```

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;

SELECT * FROM 
    measurement
WHERE
    DATE '2021-02-01' <= logdate AND logdate <= DATE '2022-04-01';

INSERT INTO measurement VALUES
(DATE '2021-04-01', 70),
(DATE '2022-04-09', 80);

COMMIT;
```