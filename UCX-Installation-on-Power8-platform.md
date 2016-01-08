The installation on Power8 is not that much different compared x86. The only tricky step is #3.  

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
8. Happy Hacking !
