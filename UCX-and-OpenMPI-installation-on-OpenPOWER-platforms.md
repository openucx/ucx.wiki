# UCX installation
The installation on OpenPOWER is not that much different compared x86. The only tricky step is #3.  

1. Get latest version of the UCX code  
`git clone https://github.com/openucx/ucx.git ucx_master`  
2. Prepare autogen  
`./autogen.sh`  
3. On Ubuntu platform the config.guess file is a bit outdated and does not have support for power. In order to resolve the issue you have to download an updated config.guess. From the root of the project:  
`wget https://github.com/shamisp/ucx/raw/topic/power8-config/config.guess`  
4. Configure:  
`mkdir build && cd build`  
`../configure --prefix /your_install_path/`  
5. Make:  
`make`  
6. Install:  
`make install`  
7. Running unit tests (gtest). This only work if gtest was installed and detected on your platform:  
`make -C test/gtest test`  

# OpenMPI and OpenSHMEM installation  

1. Get latest-and-gratest OpenMPI version:  
`git clone https://github.com/open-mpi/ompi.git`  
2. Autogen it:  
`./autogen.pl`  
3. Configure with UCX:  
`mkdir build && cd build`  
`../configure --prefix /your_install_path/ --with-ucx=/path_to_ucx_installation`  
~~Note: The current version of OpenMPI has bug in it that does not allow to build "production" build. In order to workaround the issue you can add `--enable-debug`.~~
4. Make:  
`make`  
5. Install:  
`make install`  

# Running OpenMPI with UCX
Example of the command line (for InfiniBand RC + shared memory):  
`mpirun -np 2 --mca pml ucx -x UCX_TLS="rc,sm" ./app`  