The FPGA firmware can be built using CMake and the Xilinx command line tools (preferred) or
the Xilinx ISE integrated development environment.

## Build using CMake

Building with CMake is straighforward if you already know how to use CMake. If not, please see
the [CMake documentation](https://cmake.org/documentation/). The only possible issue is finding
the Xilinx command line tools.

CMake will automatically find the Xilinx command line tools if the Xilinx binary directory
is in the `PATH`.  Otherwise, the easiest way to find them is to first set the `XILINX_ISE_BINARY_DIR`
variable in CMake and then configure again, which allows CMake to automatically find them.

It is not necessary to add the Xilinx binary directory to your PATH (or LD_LIBRARY_PATH on Linux)
to be able to compile the software using the CMake-generated makefiles.
On Linux, it is better not to modify your environment (e.g., do not run `source settings64.sh`,
as recommended by Xilinx) because the Xilinx versions of the system libraries, such as `libstdc++.so.6`,
are likely to be incompatible with other software.

When using CMake on Windows, you can choose the *NMake Makefiles* generator, or you can generate
a Visual Studio solution file.

Running `make` (on Linux) or `nmake` (on Windows) will build both versions of firmware.
Note that if you have forgotten to get a Xilinx ISE license file, the first few steps will work
and the build will fail when running the `map` tool.

Typing `make generated` or `nmake generated` will copy the MCS files from
the build tree to the source tree (`Generated` directory) if they are different.

### CMake implementation

The `cmake` subdirectory contains the files `FindXilinxISE.cmake` and `UseXilinxISE.cmake`.
The `UseXilinxISE` file defines the following macros:

* `ise_ipcoregen`: this builds the IP Core files used by the firmware
* `edk_platgen`: this builds the IP files created in Xilinx Platform Studio (XPS), for FPGA V3
* `ise_compile_fpga`: this is the main macro that compiles the FPGA firmware, using the Xilinx `xflow` tool with customized `.flw` and `.opt` files
* `ise_compile_fpga_old`: this is a previous implementation (no longer maintained) that compiles the FPGA firmware by invoking the individual Xilinx command line tools, such as `xst`, `ngdbuild`, `map` and `par`

## Build using Xilinx ISE (not recommended)

After starting the ISE integated development environment, load project file `FPGA1394V1-QLA.xise`
to build the Rev 1.x version of the firmware or `FPGA1394V2-QLA.xise` to build the Rev 2.x
version of the firmware. This will build a `.bit` file. You can then run the iMPACT utility
to generate the `.mcs` file used by `pgm1394`.

Currently, there is no XISE file for FPGA V3 and/or other companion boards (DQLA, DRAC).
