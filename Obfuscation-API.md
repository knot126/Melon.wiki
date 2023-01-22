The **Obfuscation API** can be used to scramble data so that it is harder to find directly; however, it is not cryptograpically secure and is instead designed to provide weaker encryption methods without assocaiting them directly with security.

This API might be a good choice for learning about ciphers and cryptanalysis, or obfuscating nonsensitive data such as save files or game data files.

## The lean and mean API

If you use the [Lean API variant](Lean API variant), you will see two functions:

```c
void DgObfuscateData(const char * restrict key, size_t length, uint8_t * restrict data);
void DgDeobfuscateData(const char * restrict key, size_t length, uint8_t * restrict data);
```