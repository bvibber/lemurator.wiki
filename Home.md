Welcome to the lemurator wiki!

High level goals:
* run unmodified x86 Linux binaries on JS in browser/node
* be fast!

Low level goals:
* partial user-mode Linux syscall emulation for JS code running in emulator (enough for benchmark definitely; enough for GUI if having fun doing it)
* fast x86 emulation in JS using dynamic translation of instruction traces to JS functions
* speed up the JS translation with loop reconstruction to make best use of JIT
* try to be general enough to be usable by emulators for other 32-bit ISAs in future

Later goals:
* system level emulation with devices (plug into v86?)
* and/or emulate filesystem access etc in user mode

Someday goals:
* x86_64 guest support (needs int64 in js first)
* GPU (see virtio-gpu in QEMU, virglrenderer)
* WebAssembly output? Is this feasible with the way compilation is done?

Related projects:
* [emscripten](http://emscripten.org/) - LLVM to JS translation for C/C++ and similar programs, with relooper algorithm
* [asm.js](http://asmjs.org/) - subset of JS with efficient compilation characteristics for static code
* [QEMU](http://wiki.qemu.org/) - (native) system and Linux user mode emulation using dynamic binary translation
* [v86](http://copy.sh/v86) - JS x86 emulator with nicely readable code, using interpreter loop. Not super fast but does system emulation, can boot some older linuxes

Notes
* memory management is probably a lot simpler for single process user case than a system, could theoretically do a single array? but clone(2) threading would require the still non standard SharedArrayBuffer... and default process location in virtual ram is not conducive, wants to map at a high address on x86 :(
* start with just pushing stdout for static binaries :)
* move on to some basic filesystem i/o
* at some point, evaluate difficulties of a complete kernel syscall interface versus full system emulation. Decide whether worth doing the kernel well enough to run a small GUI distribution, versus loading a real Linux into system and just emulating hardware. All about the mmu ?
* v86 does a lot of stuff like setting flags even when not used; QEMU does an optimization pass to remove these when flags not used. How feasible, how much difference?
