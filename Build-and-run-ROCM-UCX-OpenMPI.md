- [Preparation](#Preparation)
  - [Device](#Device)
  - [Sanity Check for Large BAR setting](#Sanity-Check-for-Large-BAR-setting)
  - [BIOS setting](#BIOS-setting)
  - [Install ROCm](#Install-ROCm)
- [Build](#Build)
  - [Install Pre-requisites for Open MPI on Ubuntu](#Install-Pre-requisites-for-Open-MPI-on-Ubuntu)
  - [Set environment variable](#Set-environment-variable)
  - [UCX](#UCX)
  - [Open MPI](#Open-MPI)
  - [ROCm enabled OSU](#ROCm-enabled-OSU)
- [Run](#Run)
  - [Run Intranode](#Run-Intranode)
  - [Run Internode](#Run-Internode)
- [Troubleshooting](#Troubleshooting)

# Preparation

## Device 
The LargeBar feature must be enabled on the AMD GPU, like the AMD Radeon Instinct (MI series) of the GPU cards:
* https://www.amd.com/en/graphics/servers-radeon-instinct-mi

The physical address of all system memory and PCI exported GPU device memory must be under (1<<44) for GFX9 GPUs like Vega10 (MI25) and Vega20 (MI50 or MI60). This can be set in the system BIOS according to this page:
* https://rocm.github.io/ROCmPCIeFeatures.html#bar-memory-overview

## Sanity Check for Large BAR setting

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
$ /opt/rocm/bin/hipcc $(/opt/rocm/bin/hipconfig --cpp_config) -L/opt/rocm/lib/ -lamdhip64 check_large_bar.c -o check_large_bar 
```

For example, output on a system with LargeBar enabled (no issue):
```
$ ./check_large_bar
address buf 0x14642b400000
Buf[0] = -1094795586
Buf[0] = 1
```
For example, output on a system with BIOS that is not set up for LargeBar, you would get a segmentation fault:
```
$ ./check_large_bar
address buf 0x7efa41c00000
Segmentation fault
```

## BIOS settings

To resolve the BAR memory issue mentioned above, you should check the following BIOS settings.
- For typical scenario relates to BAR, please visit [BAR Memory Overview](https://rocmdocs.amd.com/en/latest/GCN_ISA_Manuals/PCIe-features.html#bar-memory-overview) in the ROCm documentation
- In the System BIOS, look for the "PCIe/PCI/PnP Configuration"
  - For example on the Supermicro server (SYS-4029GP-TRT2), you should look into the following:
```
Advanced->PCIe/PCI/PnP configuration-> Above 4G Decoding = Enabled
Advanced->PCIe/PCI/PnP Configuration->MMIOH Base = 512G
Advanced->PCIe/PCI/PnP Configuration->MMIO High Size = 256G
```

For descriptions to all relevant BIOS settings for AMD EPYC Rome CPUs:
 - Please read "**Chapter 3.4 HPC and Telco Settings**" on pages 23-25 of the [Workload Tuning Guide for AMD EPYC™ 7002 Series Processor Based Servers](https://developer.amd.com/wp-content/resources/56745_0.80.pdf) for the recommended BIOS settings for HPC. The non-default options in the guide are highlighted at the bottom of this wiki page.
 - [AMD I/O Power Management Utility](https://developer.amd.com/iopm-utility/)

## Install ROCm
Install instruction is here:
https://rocmdocs.amd.com/en/latest/Installation_Guide/Installation-Guide.html

# Build

## Install Pre-requisites for Open MPI on Ubuntu
```
sudo apt install git m4 autoconf automake libtool flex
```

## Set environment variable
```
export INSTALL_DIR=/path/to/install
export UCX_DIR=$INSTALL_DIR/ucx
export OMPI_DIR=$INSTALL_DIR/ompi
```

## UCX
```
git clone https://github.com/openucx/ucx.git
cd ucx
# git checkout v1.10.x # optional to use v1.10.x branch
./autogen.sh
mkdir build
cd build
../contrib/configure-opt --prefix=$UCX_DIR --with-rocm=/opt/rocm --without-knem --without-cuda --enable-gtest --enable-examples 
make
make install
```

## Open MPI
```
git clone --recursive -b v4.1.x https://github.com/open-mpi/ompi.git
cd ompi
./autogen.pl
mkdir build
cd build
../configure --prefix=$OMPI_DIR --with-ucx=$UCX_DIR --without-verbs
make
make install
```

## ROCm enabled OSU

The OSU Micro Benchmarks v5.7 (12/11/2020) ([link](http://mvapich.cse.ohio-state.edu/static/media/mvapich/CHANGES-OMB.txt)) added to evaluate the performance of various primitives with AMD GPU device and ROCm support. This functionality is exposed when configured with --enable-rocm option. We can use the following steps to compile OMB:

```

wget http://mvapich.cse.ohio-state.edu/download/mvapich/osu-micro-benchmarks-5.7.tar.gz
tar xvf osu-micro-benchmarks-5.7.tar.gz
mv osu-micro-benchmarks-5.7 osu
cd osu
./configure --enable-rocm --with-rocm=/opt/rocm CC=$OMPI_DIR/bin/mpicc CXX=$OMPI_DIR/bin/mpicxx LDFLAGS="-L$OMPI_DIR/lib/ -lmpi -L/opt/rocm/lib/ $(hipconfig -C) -lamdhip64" CPPFLAGS="-std=c++11"

```

# Run

## Run Intranode

Use `UCX_RNDV_THRESH` environment variable to lower the rendezvous threshold from the 8KB default to 128B to improve the midrange performance.

```
cd osu
$OMPI_DIR/bin/mpirun -np 2 --mca btl '^openib' --mca pml ucx -x UCX_RNDV_THRESH=128 mpi/pt2pt/osu_bw -d rocm D D
```

## Run Internode

Use the `UCX_RNDV_PIPELINE_SEND_THRESH` and `UCX_RNDV_FRAG_SIZE` environment variables to improve the large messages performance between 2 nodes.

```
cd osu
$OMPI_DIR/bin/mpirun -np 2 -host <host1 ip>,<host2 ip> --mca btl '^openib' --mca pml ucx -x UCX_RNDV_PIPELINE_SEND_THRESH=256k -x UCX_RNDV_FRAG_SIZE=4m mpi/pt2pt/osu_bw -d rocm D D
```

# Troubleshooting

If you see OSU hang with error message:

```
WARNING: There was an error initializing an OpenFabrics device.
rc_iface.c:778  UCX  ERROR error modifying QP to RTR: Invalid argument
```

you are running on GID-based multi-host setup, try again with `UCX_IB_ADDR_TYPE=ib_global`.

## BIOS options

To troubleshoot performance issue, you may also want to check the system BIOS settings. As mentioned in the BIOS section above, in the "**Chapter 3.4 HPC and Telco Settings**" on pages 23-25 of the [Workload Tuning Guide for AMD EPYC™ 7002 Series Processor Based Servers](https://developer.amd.com/wp-content/resources/56745_0.80.pdf) for the recommended BIOS settings for HPC. The non-default options in the guide are highlighted here:

| Infinity Fabric Settings | Options | 
| --- | --- |
| xGMI Link Width Control | Manual |
| xGMI Max Link Width | 1 (x16) |
| xGMI Max Link Width Control | Manual |
| xGMI Force Link Width | Enable |
| xGMI Force Link Width | x16 |
| APBDIS | 1 |
| Fixed SOC P-State [see ABDIS] | P0 | 

| NUMA and Memory | Option |
| --- | --- |
| ACPI SRAT L3 Cache as NUMA Domain | default |
| ACPI SLIT Distance Control | Manual |
| ACPI SLIT Remote Relative Distance | 22 |
| NUMA Nodes per Socket (NPS) | 4/2 |
| Memory Clock Speed| 1600 MHz |
| TSME | Disabled |

| Power Efficiency Settings | Option | 
| --- | --- |
| Determinism Control | Enabled |
| Determinism Slider | Power |
| cTDP Control | Manual |
| cTDP | OPN Max |
| Package Power Limit Control | Manual |
| Package Power Limit | OPN Max |

| Processor Core Settings | Option |
| --- | --- |
| SMT Control | Disabled |

| I/O Settings | Option|
| --- | --- |
| Local APIC Mode | X2APIC |
| PCIe 10-Bit Tag Support | Enabled | 
| Preferred I/O | Enabled if Only One IB NIC |
| Preferred I/O Bus | IB NIC Bus Number |
| IOMMU | Disabled |