
# scaryhound Final Project Video

Video Link: https://drive.google.com/file/d/1w6QBmQEfliiYrLrZ_zYpBDKDqGeQxwRE/view?usp=sharing


## Topics Covered
- System Build: Configuring and compiling a custom embedded Linux OS using the Yocto Project (Poky/Kirkstone) for the qemux86-64 emulator.
- Kernel Integration: Compiling and loading a custom Linux kernel module (its_sensor.ko) to simulate hardware device data.
- User-Space Daemon: Running a custom C application (its_daemon) that reads raw data from the kernel driver.
- MQTT Telemetry: Using cJSON and mosquitto to format the sensor data and publish it to a local MQTT broker on the its/telemetry topic.

## Challenges Faced
- Yocto Build Corruption: Encountered sudden bitbake crashes that corrupted the internal pseudo database and state caches for packages like perl and strace.
- Recipe Pathing & Compilation: The Yocto build initially failed to compile the custom kernel module and daemon because the recipe was looking in the build directory instead of the source directory, and lacked the proper hooks to the Linux Kernel Makefile.
- Stale Git Caches: Build failures persisted due to naming mismatches (hyphens vs. underscores) in the C source files on GitHub, which Yocto aggressively cached.

## Lessons Learned
- State Management in BitBake: Learned how to safely recover from Yocto database corruption using targeted "bitbake -c cleanall" commands rather than wiping the entire build directory.
- Absolute Pathing in Recipes: Discovered the importance of using exact Yocto variables for the source directory to ensure the compiler targets the correct files, regardless of where the build is executing.
- Kernel Module Makefiles: Learned that when compiling kernel modules inside a Yocto recipe, it is best to point directly to the kernel source directory rather than relying entirely on a standalone GitHub Makefile.