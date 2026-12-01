## Portal 2: Hazel's Edition - Source tree

A version of the 2026 Portal 2 source code that only has changes to make it nicer to work with. No enhancements here, check out [twobluecrows/portal](https://github.com/twobluecrows/portal) for that.

This is a **hard fork** of P2ACE, as of [this commit/branch](https://github.com/P2ACE/src/tree/original).

Building instructions (currently only Windows is supported):
1. Install Visual Studio 2010 SP1 and DirectX 9 SDK
2. Clone this repository and run `build_portal2.bat`

   Make sure you have Git LFS installed and enabled, as library files are stored in LFS.
3. Open the `portal2.sln` solution in Visual Studio.
4. Select "Release" mode ("Debug" mode is slightly buggy / can sometimes not even work)
5. Build the solution.

### Errors

If you encounter a pretty big error, like, multiple lines, along the lines of "The command "call" ...", then don't worry, it *should* still work fine.
