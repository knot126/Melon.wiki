## Idea

The storage API unifies the many different kinds of storage there can be by using pools. Each pool represents a local folder or archive file, remote server for storage or a ramdisk in memory, or any other kind of storage.

For example, I could create a local file pool at `/home/$USER/Documents` with protocol `user` and open a file from `user://savegame.xml`. I could also create a remote HTTP pool to `192.168.1.1:8000` with protocol `asset-server` and load assets from `asset-server://logo.png`. Or if I really wanted to, I could create a generic HTTP pool with protocol `http` to get any file on the internet: `http://example.com/server-list.json`.

The main `DgStorage` object holds the configuration and shouldn't be confused with the pools themselves.

## Examples

```c
// Path string type
typedef const char *DgStoragePath;

/* Function pointers for various storage operations */

// Streams (only primitive operations on which others can be built)
typedef DgError (DgStorageOpenFunction)(DgStorage *storage, DgStoragePool *pool, void **context, DgStoragePath path, DgStorageFlags flags); // Path has protocol removed
typedef DgError (DgStorageCloseFunction)(DgStorage *storage, DgStoragePool *pool, void *context);

typedef DgError (DgStorageReadFunction)(DgStorage *storage, DgStoragePool *pool, void *context, size_t size, void *buffer);
typedef DgError (DgStorageWriteFunction)(DgStorage *storage, DgStoragePool *pool, void *context, size_t size, void *buffer);

typedef DgError (DgStorageGetPositionFunction)(DgStorage *storage, DgStoragePool *pool, void *context, size_t *position);
typedef DgError (DgStorageSetPositionFunction)(DgStorage *storage, DgStoragePool *pool, void *context, size_t position);
typedef DgError (DgStorageSeekFunction)(DgStorage *storage, DgStoragePool *pool, void *context, DgStorageSeekBase base, size_t offset);

// Filesystems
typedef DgError (DgStorageDeleteFunction)(DgStorage *storage, DgStoragePool *pool, DgStoragePath path);
typedef DgError (DgStorageRenameFunction)(DgStorage *storage, DgStoragePool *pool, DgStoragePath old_path, DgStoragePath new_path);
typedef DgError (DgStorageCreateFileFunction)(DgStorage *storage, DgStoragePool *pool, DgStoragePath path);
typedef DgError (DgStorageCreateFolderFunction)(DgStorage *storage, DgStoragePool *pool, DgStoragePath path);
typedef DgError (DgStorageGetObjectTypeFunction)(DgStorage *storage, DgStoragePool *pool, DgStoragePath path, DgStorageObjectType *type);

// Template storage pool type
// Pool info contains needed identifiers like protocol strings and pointers to read and write functions
typedef struct DgStoragePool {
    DgStoragePath protocol;
    void *specific_config;
    // ... functions pointers for open, close, read, write, list files, etc ... //
} DgStoragePool;

// Type of storage object
typedef enum DgStorageObjectType {
    DG_STORAGE_TYPE_NONE = 0,
    DG_STORAGE_TYPE_FILE = (1 << 0),
    DG_STORAGE_TYPE_FOLDER = (1 << 1),
    DG_STORAGE_TYPE_LINK = (1 << 2),
    DG_STORAGE_TYPE_REMOTE = (1 << 30),
    DG_STORAGE_TYPE_OTHER = (1 << 31),
};

// Main storage configuration
typedef struct DgStorage {
    DgStoragePool *pools;
    size_t pools_count;
} DgStorage;

DgError DgStorageInit(DgStorage *this, default);
DgError DgStorageFree(DgStorage *this);

// Pool manegement
DgError DgStorageAddPool(DgStorage *this, DgStoragePool *pool);
DgError DgStorageRemovePool(DgStorage *this, DgStoragePath protocol);
DgError DgStorageGetPool(DgStorage *this, DgStoragePath protocol, DgStoragePool **pool);
bool DgStorageHasPool(DgStorage *this, DgStoragePath protocol);
DgError DgStorageRenamePool(DgStorage *this, DgStoragePath old_protocol, DgStoragePath new_protocol);

// Standard filesystem functions
DgError DgStorageDelete(DgStorage *this, DgStoragePath path);
DgError DgStorageRename(DgStorage *this, DgStoragePath old_path, DgStoragePath new_path);
DgError DgStorageCreateFile(DgStorage *this, DgStoragePath path);
DgError DgStorageCreateFolder(DgStorage *this, DgStoragePath path);

DgStorageObjectType DgStorageGetObjectType(DgStorage *this, DgStoragePath path);

/* Abstract stream API */
typedef struct DgStorageStream {
    DgStoragePool *pool;
    void *context;
} DgStorageStream;


```