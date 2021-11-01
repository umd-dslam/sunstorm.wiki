This page describes the serialization format of the read and write sets of a transaction.
The overall format is:
```
<header>
<read-section>
<write-section>
```

**Header**

The format of the the header is:
```
<dbid: u32, xid: u32, read-length: u32>
```
- `dbid` is the id of the database.
- `xid` is the id of the transaction.
- `read-length` is the length of the read section.

**Read section**

Read section comprises of multiple groups, each group can be a Table group or an Index group.

A Table group is
```
<'T', relid: u32, csn: u32>
```
- `relid` is the id of the table.
- `csn` is the commit sequence number of the latest transaction that modified the table.

An Index group starts with
```
<'I', i_relid: u32, t_relid: u32, npages: u32, ntuples: u32>
```
- `i_relid` is the id of the index.
- `t_relid` is the id of the table associated with the index.
- `npages` is the number of pages read.
- `ntuples` is the number of tuples read.

followed by an array of size `npages` (possibly zero) of
```
<blocknum: u32, csn: u32>
<blocknum: u32, csn: u32>
...
```
- `blocknum` is the block number to identify the page.
- `csn` is the commit sequence number of the latest transaction that modified the page.

followed by an array of size `ntuples` of
```
<blocknum: u32, offset: u16, xmin: u32>
<blocknum: u32, offset: u16, xmin: u32>
...
```
- `blocknum` is the block number of the page containing the tuple.
- `offset` is the offset of the tuple within the page.
- `xmin` is the xmin of the tuple being read.

**Write section**

This section uses a subset of the [logical replication message formats of PostgreSQL](https://www.postgresql.org/docs/current/protocol-logicalrep-message-formats.html). The messages being used are: Relation, Insert, Update, and Delete.