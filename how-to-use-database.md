
# How to use `Database`

The Database class is a wrapper for DB-API 2.0 database access. Pass 
the `Database` constructor a config dict and/or kwargs with keys:

Pass a config dict and/or kwargs with keys:
 * module: a db-api-2 module or module name (default: "sqlite3")
 * args  : arguments to be passed to the open() method.
 * path  : file path to the db file (if applicable); if included,
           this value is prepended to args.
 * auto  : Bool; auto-init blank database if True.
 * sql   : If auto is True, a config key "sql" must also exist 
           with a dict value containing a "create" key with a 
           list of sql statements that define the structure of
           the database. This dict may also contain an "op" key
           with a dict containing named sql queries that will be
           triggered by the `Database.opq` and `Database.ops`
           methods.

Alternately, `config` may be a file-based database's path with
optional kwargs specifying the other params.
    
Alternately, `config` may be given as a file-based database's path 
with optional kwargs specifying the other params.


#### Database Features

The use of the `Database` object is much the same as the use of the
DB-API-2 object it wraps. There's an `execute` method, `commit` and
`rollback`, `open` and `close`, and several other features that match
the names of DB-API-2 objects and perform at least roughly the same
way.

The real purpose for this wrapper is in configuration for application
use. The `Database` class, when shipped with a correct set of config
file, can allow for user-selection of the various database management 
system as sqlite3, mysql, etc...

The key to this feature is in the "auto" and "sql" params. The example
below may serve to give a rough idea of how this works.

```python3
    from trix.data.database import *
    
    # create and open a database object with initialization queries
    db = Database("test.db", auto=True, sql=dict(
          create=["create table test(a,b,c)"],
          op={'add':"insert into test values(?,?,?)"}
        )
      )
    db.open()
    
    # add some records
    db.opq('add', [1,2,3])
    db.opq('add', [4,5,6])
    db.opq('add', [7,8,"nine!"])
    
    # select and retreive the records
    c = db.execute('select * from test')
    c.fetchone()
    c.fetchall()
```

