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
DgError DgFileOpen(DgFile *this, DgStreamFlags flags);
DgError DgFileClose(DgFile *this);

DgError DgFileRead(DgFile *this, size_t size, void *buffer);
DgError DgFileWrite(DgFile *this, size_t size, void *buffer);

size_t DgFileGetPosition(DgFile *this);
DgError DgFileSetPosition(DgFile *this, DgStreamSetPositionFlags flags, size_t offset);
```