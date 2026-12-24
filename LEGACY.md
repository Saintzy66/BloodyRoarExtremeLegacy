# Legacy build for Windows x64

Use the USA default.xbe in assets and the dependencies listed in README.md.
The game and generated sources target x86-64-v2. Legacy was tested with Clang 18.1.7, LLD, MSYS2 UCRT64 (GCC 16.2 headers), Ninja and CMake. Put LLVM and the UCRT64 bin directory on PATH. Run in PowerShell from the repository root, adapting the UCRT64 path.

```powershell
$flags = "--target=x86_64-w64-windows-gnu --sysroot=C:/msys64/ucrt64 -march=x86-64-v2 -pthread"
cmake --preset release -B out/legacy "-DCMAKE_C_FLAGS=$flags" "-DCMAKE_CXX_FLAGS=$flags" "-DCMAKE_EXE_LINKER_FLAGS=-static -fuse-ld=lld" -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build out/legacy --target BloodyRoarExtreme --parallel 3
Copy-Item out/legacy/BloodyRoarExtreme.exe BloodyRoarExtreme_Legacy.exe
```

Keep the x64 dxcompiler.dll and dxil.dll from sdk/dxc/bin/x64 beside the executable. Only distribute the executable, runtime libraries, notices and documentation. Users supply their own game files.
