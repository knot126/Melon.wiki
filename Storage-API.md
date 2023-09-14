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
    DgStreamWriteUInt32(&storage, &stream, 0xFFFFFFFF);
    DgStreamFree(&storage, &stream);
    
    DgStorageRemove(&storage, "fs");
}
```

## Header

Here is a simplified header file containing only the symbols that are needed to use the API:

```c

// String type for the path
typedef const char *DgStoragePath;

// The FILE*-like object
typedef struct DgStream DgStream;

// Type of storage object
typedef enum DgStorageObjectType {
	DG_STORAGE_TYPE_NONE = 0,            // File does not exist
	DG_STORAGE_TYPE_FILE = (1 << 0),     // File is a normal file
	DG_STORAGE_TYPE_FOLDER = (1 << 1),   // File is a folder
	DG_STORAGE_TYPE_LINK = (1 << 2),     // File is a link to a file or folder
	DG_STORAGE_TYPE_REMOTE = (1 << 30),  // Will not specify type because it is remote
	DG_STORAGE_TYPE_OTHER = (1 << 31),   // It is a different type (e.g. device on UNIX-like system)
} DgStorageObjectType;

// Storage seek base
typedef enum DgStorageSeekBase {
	DG_STORAGE_SEEK_RELATIVE = 0,
	DG_STORAGE_SEEK_START = 1,
	DG_STORAGE_SEEK_END = 2,
} DgStorageSeekBase;

// File open flags
typedef enum DgStorageFlags {
	DG_STREAM_READ = (1 << 0),
	DG_STREAM_WRITE = (1 << 1),
	DG_STREAM_START_AT_END = (1 << 2),
	DG_STREAM_DONT_OVERWRITE = (1 << 3),
} DgStorageFlags;

/** Function pointers for various storage and stream operations */
/** @note Please update the wiki if any of these things change! */
typedef struct DgStorage DgStorage;
typedef struct DgStoragePool DgStoragePool;

/**
 * Configuration for a single pool, which can be an instance of one of many pool
 * classes
 */
typedef struct DgStoragePool {
	// example: = "fs", "info", "ramdisk0", "assets", "http" etc
	DgStoragePath protocol;
	
	// Function pointer array
	// This is meant to point to static memory that has the functions for a pool class
	DgStorageFunctions *functions;
	
	// This is the specific config for this protocol. It is passed to the
	// functions and can contain any relevant info for that type of storage.
	void *specific_config;
} DgStoragePool;

/**
 * Configuration for storage, which can contain many pools (protocols)
 */
typedef struct DgStorage {
	DgStoragePool *pool;
	size_t         pool_count;
} DgStorage;

DgError DgStorageInit(DgStorage *this);
DgError DgStorageFree(DgStorage *this);

// Pool manegement
DgError DgStorageAddPool(DgStorage *this, DgStoragePool *pool);
DgError DgStorageRemovePool(DgStorage *this, DgStoragePath protocol); // Automatically calls free!
DgError DgStorageGetPool(DgStorage *this, DgStoragePath protocol, DgStoragePool **pool);
bool DgStorageHasPool(DgStorage *this, DgStoragePath protocol);
DgError DgStorageRenamePool(DgStorage *this, DgStoragePath old_protocol, DgStoragePath new_protocol);

// Utility functions
DgError DgStorageSplitPathIntoParts(DgStoragePath path, char **protocol, char **filename);

// Standard filesystem functions
DgError DgStorageDelete(DgStorage *this, DgStoragePath path);
DgError DgStorageRename(DgStorage *this, DgStoragePath old_path, DgStoragePath new_path);
DgError DgStorageCreateFile(DgStorage *this, DgStoragePath path);
DgError DgStorageCreateFolder(DgStorage *this, DgStoragePath path);
DgStorageObjectType DgStorageType(DgStorage *this, DgStoragePath path, DgStorageObjectType *type);

// Generic pool free function
DgError DgStoragePoolFree(DgStoragePool *pool);

/* Abstract stream API */
typedef struct DgStream {
	DgStorage *storage;
	DgStoragePool *pool;
	void *context;
} DgStream;

DgError DgStreamOpen(DgStorage *this, DgStream *context, DgStoragePath path, DgStorageFlags flags);
DgError DgStreamClose(DgStream *context);

DgError DgStreamRead(DgStream *context, size_t size, void *buffer);
DgError DgStreamWrite(DgStream *context, size_t size, void *buffer);

DgError DgStreamGetPosition(DgStream *context, size_t *position);
DgError DgStreamSetPosition(DgStream *context, size_t position);
DgError DgStreamSeek(DgStream *context, DgStorageSeekBase base, int64_t offset);

// Extra functions
size_t DgStreamLength(DgStream *context);

// Even more functions!
// Reads
DgError DgStreamReadInt8(DgStream *context, int8_t* data);
DgError DgStreamReadUInt8(DgStream *context, uint8_t* data);
DgError DgStreamReadInt16(DgStream *context, int16_t* data);
DgError DgStreamReadUInt16(DgStream *context, uint16_t* data);
DgError DgStreamReadInt32(DgStream *context, int32_t* data);
DgError DgStreamReadUInt32(DgStream *context, uint32_t* data);
DgError DgStreamReadInt64(DgStream *context, int64_t* data);
DgError DgStreamReadUInt64(DgStream *context, uint64_t* data);
DgError DgStreamReadFloat32(DgStream *context, float* data);
DgError DgStreamReadFloat64(DgStream *context, double* data);
// Writes
DgError DgStreamWriteInt8(DgStream *context, int8_t data);
DgError DgStreamWriteUInt8(DgStream *context, uint8_t data);
DgError DgStreamWriteInt16(DgStream *context, int16_t data);
DgError DgStreamWriteUInt16(DgStream *context, uint16_t data);
DgError DgStreamWriteInt32(DgStream *context, int32_t data);
DgError DgStreamWriteUInt32(DgStream *context, uint32_t data);
DgError DgStreamWriteInt64(DgStream *context, int64_t data);
DgError DgStreamWriteUInt64(DgStream *context, uint64_t data);
DgError DgStreamWriteFloat32(DgStream *context, float data);
DgError DgStreamWriteFloat64(DgStream *context, double data);
```