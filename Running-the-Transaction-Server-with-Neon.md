The following instructions require [neon](https://github.com/DSLAM-UMD/neon) with `remotexact` branch checked out. We are going to create a 2-region deployment of neon (there is also an additional "global region" so there are 3 regions in total).

# Set up multi-region neon
You can now use the `neonctl` to easily start a local multi-region neon cluster or follow the instructions in the "Set up manually" section to do it manually.

## Set up with the `neonctl` tool
The tool is located in the `tools` directory. Before running the tool, you need to set the environment variable `NEON_DIR` to the source directory of neon.
```bash
export NEON_DIR=~/src/neon
```

After that, you can create a neon cluster of 3 regions (plus the global region) with.
```bash
python3 tools/neonctl.py create ~/neon_data -r 3
```

Start the cluster.
```bash
python3 tools/neonctl.py start ~/neon_data
```
Stop the cluster.
```bash
python3 tools/neonctl.py stop ~/neon_data
```
Destroy the cluster
```bash
python3 tools/neonctl.py destroy ~/neon_data
```


## Set up manually
Create an empty directory somewhere to store the databases. Create a bash script called `env` with the following content. Remember to replace `<path-to-neon>` with the absolute path to the root of the neon repo.
```bash
NEON_PATH=<path-to-neon>
export POSTGRES_DISTRIB_DIR=$NEON_PATH/pg_install/v14
alias neon=$NEON_PATH/target/debug/neon_local
```

Run `source env` to export the environment variable and create the convenient alias.

### Set up the bootstrapping database

Create a directory called `r0` and change to it, then initialize a database and start neon:
```bash
neon init --pg-version 14
neon start
neon tenant create --set-default --pg-version 14
```

Start a postgres instance on the `r0` branch
```bash
neon endpoint start r0 --pg-version 14
```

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

Create two new directories called `r1` and `r2` then run the `clone-neon` script in this repo to create another copy of the database for other regions (you may need to install the python package toml to run the script):
```bash
$ python3 tools/neonclone.py r0 r1 -o 1
2023-06-13 12:19:24,712  INFO - Found '.neon' in '../neon-data/r0/'
2023-06-13 12:19:24,759  INFO - Cloned '.neon' to '../neon-data/r1/'
2023-06-13 12:19:24,760  INFO - Updated 'pageserver.toml/listen_http_addr':     127.0.0.1:9898 => 127.0.0.1:9899
2023-06-13 12:19:24,760  INFO - Updated 'pageserver.toml/listen_pg_addr':       127.0.0.1:64000 => 127.0.0.1:64001
2023-06-13 12:19:24,760  INFO - Updated 'pageserver.toml/id':   1 => 2
2023-06-13 12:19:24,761  INFO - Updated 'config/pageserver.listen_http_addr':   127.0.0.1:9898 => 127.0.0.1:9899
2023-06-13 12:19:24,761  INFO - Updated 'config/pageserver.listen_pg_addr':     127.0.0.1:64000 => 127.0.0.1:64001
2023-06-13 12:19:24,762  INFO - Updated 'config/xactserver.listen_pg_addr':     127.0.0.1:10000 => 127.0.0.1:10001
2023-06-13 12:19:24,762  INFO - Updated 'config/pageserver.id': 1 => 2
2023-06-13 12:19:24,762  INFO - Updated 'config/safekeepers.http_port': 7676 => 7677
2023-06-13 12:19:24,762  INFO - Updated 'config/safekeepers.pg_port':   5454 => 5455
2023-06-13 12:19:24,763  INFO - Renamed 'safekeepers/sk1' to 'safekeepers/sk2'
$ python3 tools/neonclone.py r0 r2 -o 2
2023-06-13 12:21:03,885  INFO - Found '.neon' in '../neon-data/r0/'
2023-06-13 12:21:03,932  INFO - Cloned '.neon' to '../neon-data/r2/'
2023-06-13 12:21:03,933  INFO - Updated 'pageserver.toml/listen_http_addr':     127.0.0.1:9898 => 127.0.0.1:9900
2023-06-13 12:21:03,933  INFO - Updated 'pageserver.toml/listen_pg_addr':       127.0.0.1:64000 => 127.0.0.1:64002
2023-06-13 12:21:03,933  INFO - Updated 'pageserver.toml/id':   1 => 3
2023-06-13 12:21:03,934  INFO - Updated 'config/pageserver.listen_http_addr':   127.0.0.1:9898 => 127.0.0.1:9900
2023-06-13 12:21:03,934  INFO - Updated 'config/pageserver.listen_pg_addr':     127.0.0.1:64000 => 127.0.0.1:64002
2023-06-13 12:21:03,934  INFO - Updated 'config/xactserver.listen_pg_addr':     127.0.0.1:10000 => 127.0.0.1:10002
2023-06-13 12:21:03,934  INFO - Updated 'config/pageserver.id': 1 => 3
2023-06-13 12:21:03,934  INFO - Updated 'config/safekeepers.http_port': 7676 => 7678
2023-06-13 12:21:03,934  INFO - Updated 'config/safekeepers.pg_port':   5454 => 5456
2023-06-13 12:21:03,935  INFO - Renamed 'safekeepers/sk1' to 'safekeepers/sk3'
```

As can be seen in this log, in addition to cloning the database, this tool also changes the port numbers in the config so that the 2 copies of neon do not collide with each other when running on the same machine.

**NOTE**: If you have more than 2 regions, use different number for the `-o` argument of the `neonclone` script. This argument is used for offsetting the port numbers so that they do not collide when running on the same machine. For deployment on multiple machines, use the `-n` argument instead to set different hostnames.

### Start multi-region neon
Change to `r0` and start the global region:
```bash
neon start
neon endpoint start r0
```
Change to `r1` directory then create and start a new endpoint
```bash
neon start
neon endpoint create r1 --branch-name r1 --pg-port 55434 --http-port 55435 --pg-version 14
neon endpoint start r1
```
Change to `r2` and do the same thing, with the arguments switched to `r2` and the port set up accordingly
```bash
neon start
neon endpoint create r2 --branch-name r2 --pg-port 55436 --http-port 55437 --pg-version 14
neon endpoint start r2
```


# Start the transaction servers
In the transaction server repo
```bash
RUST_LOG=debug target/debug/xactserver \
  --node-id 0 \
  --listen-pg 127.0.0.1:10000 \
  --connect-pg postgresql://cloud_admin@localhost:55432/postgres \
  --nodes http://localhost:23000,http://localhost:23001,http://localhost:23002 \
  --listen-http 127.0.0.1:8080
```
```bash
RUST_LOG=debug target/debug/xactserver \
  --node-id 1 \
  --listen-pg 127.0.0.1:10001 \
  --connect-pg postgresql://cloud_admin@localhost:55434/postgres \
  --nodes http://localhost:23000,http://localhost:23001,http://localhost:23002 \
  --listen-http 127.0.0.1:8081
```
```bash
RUST_LOG=debug target/debug/xactserver \
  --node-id 2 \
  --listen-pg 127.0.0.1:10002 \
  --connect-pg postgresql://cloud_admin@localhost:55436/postgres \
  --nodes http://localhost:23000,http://localhost:23001,http://localhost:23002 \
  --listen-http 127.0.0.1:8082
```
# Example multi-region transactions
Connect to the global region to run DDL statements
```bash
psql -p55432 -h localhost -U cloud_admin postgres
```
Here we're creating table `measurement` partitioned by the `logdate` column with 2 partitions `measurement_2021` and `measurement_2022`, then assign 2 different regions for the 2 partitions:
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

Connect to one of the other regions to run DML statements:
```
psql -p55434 -h localhost -U cloud_admin postgres
```
```sql
INSERT INTO measurement VALUES
(date '2021-01-01', 10),
(date '2021-02-10', 20),
(date '2021-03-03', 30),
(date '2022-01-05', 40),
(date '2022-02-15', 50),
(date '2022-03-06', 60);
```

You should be able to see the data from any region:
```sql
postgres=# select * from measurement;
  logdate   | value
------------+-------
 2021-01-01 |    10
 2021-02-10 |    20
 2021-03-03 |    30
 2022-01-05 |    40
 2022-02-15 |    50
 2022-03-06 |    60
(6 rows)
```

Some multi-region transactions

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

**NOTE**: We need to set the isolation level to `serializable` because we embed the read/write set collection code inside the SSI predicate lock functions, which are only activated at `serializable` level.