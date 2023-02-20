The **Obfuscation API** can be used to scramble data so that it is harder to find directly; however, it is not cryptograpically secure and is instead designed to provide weaker encryption methods without assocaiting them directly with security.

This API might be a good choice for learning about ciphers and cryptanalysis, or obfuscating nonsensitive data such as save files or game data files.

## The simple API

If you use the default (simple) obfuscation API, you will see two functions:

```c
void DgObfuscateData(const char * restrict key, size_t length, uint8_t * restrict data);
void DgDeobfuscateData(const char * restrict key, size_t length, uint8_t * restrict data);
```

These work on already allocated memory blocks and an obfuscation (encryption) key, as you can probably guess. You can just call `DgObfuscateData` to obfuscate and `DgDeobfuscateData` to deobfuscate.

For example, if I have a save file I want to encrypt, I can write:

```c
char save_data[] = "<save name=\"Someone\"><highscore date=\"2008-12-15\" value=\"17628\" type=\"endless\"/></save>";
size_t size = DgStringLength(save_data);

DgObfuscateData("l33tg4m35", size, save_data);
DgFileSave(NULL, "user://save0.xml", size, save_data);
```

And to decrypt it:

```c
size_t length;
char *save_data;

DgFileLoad(NULL, "user://save0.xml", &length, &save_data);
DgDeobfuscateData("l33tg4m35", size, save_data);
```

## The complex API

The complex API provides more functions as well as some generic wrapper functions:

```c
void DgObfuscate_Rot13(size_t length, uint8_t * restrict data);
void DgObfuscate_Polyalphabetic(const char * restrict key, char static_shift, size_t size, uint8_t * restrict data);
void DgDeobfuscate_Polyalphabetic(const char * restrict key, char static_shift, size_t size, uint8_t * restrict data);
void DgObfuscate_SEA1(const char * restrict key, size_t length, uint8_t * restrict data);

void DgObfuscateData(DgObfuscateAlgorithm algorithm, const char * restrict key, size_t length, uint8_t * restrict data);
void DgDeobfuscateData(DgObfuscateAlgorithm algorithm, const char * restrict key, size_t length, uint8_t * restrict data);
```