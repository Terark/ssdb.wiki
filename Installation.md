### 1.Get our modified RocksDB and compile it
```
https://github.com/Terark/rocksdb.git
cd rocksdb
make static_lib
```

### 2.Download TerarkDB
Download [TerarkDB](#) and uncompress to `/path/to/TerarkDB`

### 3.Make
```
env ROCKS_DB_HOME=path/to/rocksdb TERARK_ZIP_TABLE_HOME=path/to/terark-zip-rocksdb make
```

### 4.Run
```
LD_LIBRARY_PATH=path/to/rocksdb_lib_dir:path/to/terark_zip_table_lib_home ./ssdb-server ssdb.conf
```

### 5.Terark options
All options are set in ssdb.conf. Set `terark_enable: yes` to enable TerarkDB, otherwise offical RocksDB will be used.
More about Terark options can be found [here](https://github.com/Terark/terarkdb/wiki/Try-TerarkDB-With-Minimal-Effort#33enable-terark-algorithms)