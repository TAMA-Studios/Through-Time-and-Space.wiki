As a portion of TTS uses Rust for things like the Grammar Nazi, BOTI, etc, you will have to have the following in your PATH

rustc
cargo
cross

If the following are not on your path, you may tell TTS where they are on your system using the following gradle.properties values

```
RUSTC_PATH=/path/to/rustc
CROSS_PATH=/path/to/cross
CARGO_PATH=/path/to/cargo
```

In order to build and generate the necessary Rust natives, you must run the following command

`./gradlew copyNative_x86_64_unknown_linux_gnu copyNative_x86_64_pc_windows_gnu jarJar`

Once the natives are finished compiling and are copied, you may run `./gradlew build` to build the jar

Note: You only need to compile and copy the rust natives *IF* the rust code has been modified. If the rust code is the exact same, it does not need to be recompiled.

Note: I've not tested building the rust natives on macOS or Windows. If you are on either platform you can try compiling them but if it fails you can either use WSL, a VM, or just copy the natives from this repo. They're located in `/src/main/resources/natives`. For Mac you'll need to rip the natives from a built .jar, they're not included in this repo, but are compiled automatically by GitHub's actions, as I do not own a Mac.