> **NOTE**
> 
> This is rather complicated, partially due to the way that storage works. But if there is anything that can be simplified, then it should be.

## Idea

The storage API abstracts the many different kinds of storage there can be by using *storage pools*, which are collections of files and folders on one type of storage. A pool could be a local folder or archive file, remote server for storage or a ramdisk in memory, or any other kind of storage.

Types of pools, for example ones that work on the native file system or ones that work with ZIP files, are called *pool classes* or *pool types*. In order to make the API generic and portable, the Storage API does not work with pool classes itself. Each storage class must create the pool and is responsible for most of the heavy work, like making sure the call makes sense for the storage type and making the function calls.

Here is an example which uses a filesystem module to create a pool, then writes a file called "myfile.txt" to that pool.

```c
DgStoragePool *DgFilesystemCreatePool(DgStoragePool *pool, DgStoragePath protocol, DgStoragePath base_folder);

int main(void) {
    DgStorage storage;
    
    DgStorageInit(&storage);
    DgStorageAdd(&storage, DgFilesystemCreatePool(&pool, "fs", "/home/user/.melon-test/"));
    
    DgStream stream;
    DgStreamInit(&storage, &stream, "fs://myfile.txt", DG_STREAM_READ | DG_STREAM_WRITE);
    DgStreamWriteUnsigned32(&storage, &stream, 0xFFFFFFFF);
    DgStreamFree(&storage, &stream);
    
    DgStorageRemove(&storage, "fs");
}
```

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

// Specific config destruction
typedef DgError (DgStorageFreeSpecificConfig)(DgStorage *storage, DgStoragePool *pool);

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

DgError DgStorageInit(DgStorage *this);
DgError DgStorageFree(DgStorage *this);

// Pool manegement
DgError DgStorageAddPool(DgStorage *this, DgStoragePool *pool);
DgError DgStorageRemovePool(DgStorage *this, DgStoragePath protocol); // Automatically calls free!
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