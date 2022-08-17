# GPU Compute API scratch work

This is a draft API that isn't the real API.

```c
/**
 * DgDevice - the only part that really is part of the compute API
 */
typedef struct DgDevice DgDevice; // implementation defined (different for OpenCL and Vulkan backend)

DgError DgDeviceInit(DgDevice * const restrict this, DgDeviceLayout * const restrict layout);
void DgDeviceFree(DgDevice * const restrict this);

DgDeviceStatus DgDeviceGetStatus(DgDevice * const restrict this);
DgError DgDeviceReset(DgDevice * const restrict this);
DgError DgDeviceWait(DgDevice * const restrict this);
DgError DgDeviceStop(DgDevice * const restrict this);

DgError DgDeviceAddProgramlet(DgDevice * const restrict this, DgProgramlet * const restrict this, size_t *id);

DgError DgDeviceAddMemory(DgDevice * const restrict this, size_t id, size_t variable, size_t size, void *memory);
DgError DgDeviceRemoveMemory(DgDevice * const restrict this, size_t id, size_t variable);
DgError DgDeviceClearMemory(DgDevice * const restrict this, size_t id, size_t variable, uint8_t set); // basically memset(variable, 0, count)
DgError DgDeviceRetriveMemory(DgDevice * const restrict this, void *memory, size_t id, size_t variable, size_t size);

DgError DgDeviceStartProgramlet(DgDevice * const restrict this, size_t count, size_t id);
DgError DgDeviceStartProgramletAtFunction(DgDevice * const restrict this, size_t count, size_t id, size_t function_address);

// Utility functions
DgDeviceHardware *DgDeviceHardwareList(size_t * restrict count, DgDeviceHardware ** restrict hardware);
```

```c
/**
 * Programlets are more just bookkeeping and compute kernel management
 */
typedef struct DgProgramlet DgProgramlet; // programlet is just a shader

DgError DgProgramletInit(DgProgramlet * const restrict this);
void DgProgramletFree(DgProgramlet * const restrict this);

DgError DgProgramletAddSource(DgProgramlet * const restrict this, DgProgramletSourceProperties * const restrict properties);
DgError DgProgramletRecompile(DgProgramlet * const restrict this);

size_t DgProgramletGetVariable(DgProgramlet * const restrict this, const char * const restrict name);
size_t DgProgramletGetFunction(DgProgramlet * const restrict this, const char * const restrict name);
size_t DgProgramletGetResultVariable(DgProgramlet * const restrict this, const char * const restrict function_name)
```

 * In a programlet you will need to specify both inputs and outputs explicitly. The result variable is what is returned at the end of the main function.
   * A lot of things should be done in programlets (which are just compute shaders/kernels/etc..) - for example if we give a lot of optimisation info then it should be in the shader since that is less of a pain to change.
 * You can choose more than one device to run these queues on using DevicePhysicalLayout which should be able to group homo- and hetro- generous compute well. 
 * I do want to be able to have a "select all devices" mode so you can run things across all devices (cpus, gpus, etc.) so for example if you don't use much of the CPU during a very linear phrase it can do some graphics work for you.
   * Keep the system loaded and make use of all hardware !!!
     * Maybe should have a way to limit performance to keep system from dying a heat death. Espeically with 400W+ video cards...
 * This module focuses on *data-parallelism*, or running many of the same task at once (graphics, physics, etc.). 

## Examples

```c
DgDevice *device;
DgProgramlet *programlet;
size_t instance;

void render_init(void) {
    // Error checks skipped ...
    device = DgAlloc(sizeof *device);
    graphics_programlet = DgAlloc(sizeof *programlet);
    
    // Initialise programlet
    DgProgramletInit(programlet);
    DgProgramletLoadSourceFromFile(programlet, NULL, "source://graphics.plet");
    DgProgramletRecompile(programlet);
    
    // Create device
    DgError status = DgDeviceInit(device, NULL);
    
    // Add programlet
    DgDeviceAddProgramlet(device, programlet, &instance);
}

void render_update(void) {
    if (!DgDeviceGetStatus(device)) { // Okay!
        DgDeviceWait(device);
    }
}

void render_free(void) {
    DgDeviceFree(device);
    DgProgramletFree(programlet);
    DgFree(programlet);
    DgFree(device);
}
```