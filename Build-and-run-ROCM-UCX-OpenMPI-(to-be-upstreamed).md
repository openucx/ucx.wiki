## Preparation

### Set environment variable
```
export INSTALL_DIR=/path/to/install
export UCX_DIR=$INSTALL_DIR/ucx
export OMPI_DIR=$INSTALL_DIR/ompi
export GDR_DIR=$INSTALL_DIR/gdr
export LD_LIBRARY_PATH=$GDR_DIR/lib64:$LD_LIBRARY_PATH
```

### Get the code
Before upstreamed, code for UCX can be get from:
https://github.com/yuq/ucx/commits/yuq-upstream

### Install ROCM
Install instruction is here:
https://rocm.github.io/ROCmInstall.html

### Install GDRCopy
```
git clone https://github.com/NVIDIA/gdrcopy.git
cd gdrcopy
make PREFIX=$GDR_DIR lib install
```

## Build

### UCX
```
git clone https://github.com/yuq/ucx.git -b yuq-upstream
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
```
cd osu
$OMPI_DIR/bin/mpirun -np 2 --allow-run-as-root -mca pml ucx -x UCX_RNDV_SCHEME=get_zcopy -x UCX_TLS=rc,sm,rocm_cpy,rocm_gdr,rocm_ipc mpi/pt2pt/osu_bw -d rocm D D
```