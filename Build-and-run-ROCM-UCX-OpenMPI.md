## Preparation

### Device 
The LargeBar feature must be enabled on the AMD GPU, like the AMD Radeon Instinct (MI series) of the GPU cards:
* https://www.amd.com/en/graphics/servers-radeon-instinct-mi

The physical address of all system memory and PCI exported GPU device memory must be under (1<<44) for GFX9 GPUs like Vega10 (MI25) and Vega20 (MI50 or MI60). This can be set in the system BIOS according to this page:
* https://rocm.github.io/ROCmPCIeFeatures.html#bar-memory-overview

You can use the code below as a sanity check for BAR setting. If the Large BAR is not enabled, running this example would cause a segmentation fault. The setting is usually enabled in the BIOS. If it is not set up correctly, segmentation fault in ROCm UCT would show up in UCX (or when UCX is used in Open MPI).
```
#include <stdio.h>
#include "hip/hip_runtime.h"

int main(int argc, char ** argv) {
  int * buf;
  hipMalloc((void**)& buf, 100);
  printf("address buf %p \n", buf);
  printf("Buf[0] = %d\n", buf[0]);
  buf[0] = 1;
  printf("Buf[0] = %d\n", buf[0]);
  return 0;
}
```

Compile the check_large_bar.c example:
```
$ hcc $(/opt/rocm/bin/hipconfig --cpp_config) -L/opt/rocm/lib/ -lhip_hcc check_large_bar.c -o check_large_bar 
```

For example, output on a system without LargeBar issue:
```
$ ./check_large_bar
address buf 0x14642b400000
Buf[0] = -1094795586
Buf[0] = 1
```
For example, output on a system with BIOS that is not set up for LargeBar:
```
$ ./check_large_bar
address buf 0x7efa41c00000
Segmentation fault
```
For example, on the Supermicro server (SYS-4029GP-TRT2), we need to change the following BIOS setting to make it work:
- Go to the BIOS, and look for the "PCIe/PCI/PnP Configuration"
- modify the "MMIO High Base" from "56T" to "4T"

### Install ROCM
Install instruction is here:
https://rocm.github.io/ROCmInstall.html

## Build

### Set environment variable
```
export INSTALL_DIR=/path/to/install
export UCX_DIR=$INSTALL_DIR/ucx
export OMPI_DIR=$INSTALL_DIR/ompi
export GDR_DIR=$INSTALL_DIR/gdr
export LD_LIBRARY_PATH=$GDR_DIR/lib64:$LD_LIBRARY_PATH
```

### GDRCopy
```
git clone https://github.com/NVIDIA/gdrcopy.git
cd gdrcopy
git checkout -b v1.3 tags/v1.3
mkdir -p $GDR_DIR/lib64 $GDR_DIR/include
make PREFIX=$GDR_DIR lib install
```

### UCX
```
git clone https://github.com/openucx/ucx.git
cd ucx
./autogen.sh
mkdir build
cd build
../contrib/configure-release --prefix=$UCX_DIR --with-rocm=/opt/rocm --with-gdrcopy=$GDR_DIR
make
make install
```

### OpenMPI
```
git clone https://github.com/open-mpi/ompi.git
cd ompi
./autogen.pl
mkdir build
cd build
../configure --prefix=$OMPI_DIR --with-ucx=$UCX_DIR
make
make install
```

### ROCM enabled OSU
This is an OSU version which has been ported to ROCM stack.
```
git clone https://github.com/yuq/osu-micro-benchmarks-5.3.2.git osu
cd osu
./configure --enable-rocm --with-rocm=/opt/rocm CC=$OMPI_DIR/bin/mpic++ CXX=$OMPI_DIR/bin/mpicxx LDFLAGS="-L$OMPI_DIR/lib/ -lmpi -L/opt/rocm/lib/ -lhip_hcc" CPPFLAGS="-std=c++11"
make
```

## Run
### intra node
```
cd osu
$OMPI_DIR/bin/mpirun -np 2 --allow-run-as-root -mca pml ucx -x UCX_TLS=rc,sm,rocm_cpy,rocm_gdr,rocm_ipc mpi/pt2pt/osu_bw -d rocm D D
```

### inter node
```
cd osu
$OMPI_DIR/bin/mpirun -np 2 -host <host1 ip>,<host2 ip> --allow-run-as-root -mca pml ucx -x UCX_TLS=rc,sm,rocm_cpy,rocm_gdr,rocm_ipc mpi/pt2pt/osu_bw -d rocm D D
```

If you see OSU hang with error message:
```
WARNING: There was an error initializing an OpenFabrics device.
rc_iface.c:778  UCX  ERROR error modifying QP to RTR: Invalid argument
```
you are running on GID-based multi-host setup, try again with `UCX_IB_ADDR_TYPE=ib_global`.