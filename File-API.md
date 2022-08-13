```cpp
typedef char *DgFilePath;
typedef uint16_t DgFileFlags;
typedef struct DgFile DgFile;

/* Public API */
DgError DgFileLoad(DgStorage *storage, DgFilePath path, size_t *size, void **buffer);
DgError DgFileSave(DgStorage *storage, DgFilePath path, size_t size, void *buffer);
DgError DgFileAppend(DgStorage *storage, DgFilePath path, size_t size, void *buffer);

DgError DgFileOpenStream(DgStream *stream, DgStorage *storage, DgFilePath path, DgFileFlags flags);

/* Private API for file streams */
/* This is a *provider* for DgStorage streams on the local disk. */
DgError DgFileOpen(DgStorage *storage, DgFile *this, DgStoragePath path, DgStreamFlags flags);
DgError DgFileClose(DgStorage *storage, DgFile *this);

DgError DgFileRead(DgStorage *storage, DgFile *this, size_t size, void *buffer);
DgError DgFileWrite(DgStorage *storage, DgFile *this, size_t size, void *buffer);

size_t DgFileGetPosition(DgStorage *storage, DgFile *this);
DgError DgFileSetPosition(DgStorage *storage, DgFile *this, DgStreamSetPositionFlags flags, size_t offset);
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