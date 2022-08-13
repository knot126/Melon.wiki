```cpp
typedef uint16_t DgFileFlags;

/* Public API */
DgError DgFileLoad(DgStorage *storage, DgStoragePath path, size_t *size, void **buffer);
DgError DgFileSave(DgStorage *storage, DgStoragePath path, size_t size, void *buffer);
DgError DgFileAppend(DgStorage *storage, DgStoragePath path, size_t size, void *buffer);

DgError DgFileOpenStream(DgStream *stream, DgStorage *storage, DgStoragePath path, DgFileFlags flags);
```

## Example usage

```c
#include "error.h"
#include "file.h"

void example(void) {
    void *buffer;
    size_t buffer_length;
    
    // NULL to use default storage configuration
    DgError result = DgFileLoad(NULL, "assets://somefile.txt", &buffer_length, &buffer);
    
    if (DgErrorFatal(result)) {
        DgLog(DG_LOG_ERROR, "Ahh! Failed to load file stream!!");
    }
    
    // ... maybe do something with the file ...
    
    DgFileSave(NULL, "assets://otherfile.txt", buffer_length, buffer);
}

void another_example(void) {
    DgStream stream;
    
    // Opening a stream and then using DgStream generic interface
    if (DgFileOpenStream(&stream, NULL, "user://helloworld.txt", DG_FILE_READ | DG_FILE_WRITE) != DG_ERROR_SUCCESSFUL) {
        return;
    }
    
    DgStreamWriteString(&stream, "Hello, DgStream!\n");
    DgStreamFree(&stream);
}

void load_adverts(size_t size, void *buffer) {
    // Using storage with HTTP file loading
    DgError error = DgFileLoad(NULL, "https://192.168.1.134:8000/get-ads", &size, &buffer);
    
    switch (error) {
        case DG_ERROR_SUCCESSFUL: break;
        case DG_ERROR_NOT_FOUND: DgLog(DG_LOG_ERROR, "Ads file was not found!"); break;
        case DG_ERROR_NOT_CONNECTED: DgLog(DG_LOG_ERROR, "Could not connect to ads server!"); break;
        default: DgLog(DG_LOG_ERROR, "There was an error loading ads!"); break;
    }
}
```

# Local File Storage API

This is the API that is used with the Storage API to provide local file stores.

```cpp
/* Private API for file streams */
typedef struct DgFile DgFile;

DgError DgFileOpen(DgStorage *storage, DgStoragePool *pool, DgFile **this, DgStoragePath path, DgStorageFlags flags);
DgError DgFileClose(DgStorage *storage, DgStoragePool *pool, DgFile *this);

DgError DgFileRead(DgStorage *storage, DgStoragePool *pool, DgFile *this, size_t size, void *buffer);
DgError DgFileWrite(DgStorage *storage, DgStoragePool *pool, DgFile *this, size_t size, void *buffer);

DgError DgFileGetPosition(DgStorage *storage, DgStoragePool *pool, DgFile *this, size_t *position);
DgError DgFileSetPosition(DgStorage *storage, DgStoragePool *pool, DgFile *this, size_t position);
DgError DgFileSeek(DgStorage *storage, DgStoragePool *pool, DgFile *this, DgStorageSeekBase base, size_t position);

DgError DgFileDelete(DgStorage *storage, DgStoragePool *pool, DgStoragePath path);
DgError DgFileRename(DgStorage *storage, DgStoragePool *pool, DgStoragePath old_path, DgStorage new_path);
DgError DgFileCreateFile(DgStorage *storage, DgStoragePool *pool, DgStoragePath path);
DgError DgFileCreateFolder(DgStorage *storage, DgStoragePool *pool, DgStoragePath path);

DgError DgFileInitPool(DgStoragePool *this, DgStoragePath protocol, const char *basedir);
DgError DgFileFreePool(DgStoragePool *this);
```