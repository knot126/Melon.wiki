# Storage module

It is kind of hard to describe the storage module, but essentially the storage module provides a generic interface for file systems, or basically anything else that is represented by URIs and streams.

**Storage interface modules** can be created such that a generic stream API provides the functionality needs to access a variety of folders, archives, servers, file systems, ramdisks and other streams using only a few generic functions. Each SIM has a function (like `DgFilePoolInit()`) that creates a new *pool* with an assocaited *protocol* that then allows access to files using a generic file system and stream API. For example, there could be a SIM for loading files from the home folder, the assets folder or over HTTP:

```c
DgStoragePool *pool;

DgStorageAddPool(NULL, DgFilePoolInit(&pool, "user", "/home/user"));
DgStorageAddPool(NULL, DgFilePoolInit(&pool, "assets", "../assets"));
DgStorageAddPool(NULL, DgHTTPPoolInit(&pool, "http", "game.myserver.com"));
```

----

After that, you can use the generic storage and stream functions to open, load and save files as well as move them around the filesystem.

```c
DgStorage storage;

DgStorageInit(&storage);
```
