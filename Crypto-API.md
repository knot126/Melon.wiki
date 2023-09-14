> **Note**
> 
> We are thinking about splitting Melon's cryptography implementations into Dragonfruit as a seprate library, and then providing the Melon Crypto API as a wrapper around them. Regardless, we still plan to support mature cryptography libraries like libsodium as backends rather than using custom crypto (for good reasons!!!).

The **Crypto API** provides easy to use wrapper APIs for various cryptographic operations. The API is not currently complete and only random number generation is supported at the moment.

It should be noted that only random number generaion and unauthenticated ChaCha20 symmetric encryption is available without libsodium. Random numbers and basic ChaCha20 are relatively easy to get right, but other things aren't and we don't want to risk bad crypto.

## Random numbers

```c
DgError DgRandom(size_t size, void *buffer);
DgError DgCryptoRandom(size_t size, void *buffer); // Being renamed in the future
```

Generates `size` bytes of secure random data, placed in `buffer`. If there are any errors, an appropiate error status is returned.

### Example

```c
void randomise() {
    unsigned int example_var = 0;
    
    DgLog(DG_LOG_INFO, "Before randomise: %x", example_var);
    DgRandom(sizeof example_var, &example_var);
    DgLog(DG_LOG_INFO, "After randomise: %x", example_var);
}
```