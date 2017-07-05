Single static UCX library with necessary IB libs included may be useful for application linking on the machines with no OFED installed. To create such a library the script from [PR #1671](https://github.com/openucx/ucx/pull/1671) needs to be used.

## HOWTO build a single static UCX library

1. Run the following command in the UCX src path to build a set of UCX libraries:
```
$ make distclean && ./autogen.sh && ./contrib/configure-release --prefix=${YOUR_UCX_INST_PATH} && make install -j20
```
Where `$YOUR_UCX_INST_PATH` is a folder where UCX libraries will be installed. It can be `${PWD}/install`, for instance.
If the final application is supposed to be run on the machine with no AVX support, `--without-avx` option needs to be added to the configure command. 

2. Run `build_static_lib.sh` script to build a single static UCX library:
```
$ ./build_static_lib.sh -u ${YOUR_UCX_INST_PATH}
```
This command builds UCX static library (`libucx.a`) and saves it in the `${YOUR_UCX_INST_PATH}/lib` folder. 

If there is a need to store the library in some other folder, `-o` parameter can be used as follows:
```
$ ./build_static_lib.sh -u ${YOUR_UCX_INST_PATH} –o ${DESIRED_OUT_PATH}
```

3. Then the application can be linked with this static library as follows (shown using `ucp_hello_world.c` as an example):
```
$ gcc -o ucp_hello_world ./ucp_hello_world.c  -Wl,--whole-archive  ${UCX_LIB}/libucx.a -I${UCX_INSTALL_PATH}/include \
  -Wl,--no-whole-archive  -lpthread -ldl -lrt  -lbfd –lm
```
Where UCX_LIB is a folder which contains static UCX library and `$UCX_INSTALL_PATH` points to the include folder of UCX distribution.

## Troubleshooting

1. If the following errors appear during application linkage:
```
ib_md.c:535: undefined reference to `numa_available'
ib_md.c:541: undefined reference to `numa_allocate_nodemask'
ib_md.c:548: undefined reference to `get_mempolicy'
```
It is needed to add `–lnuma` option to the application compilation string

2. If the following errors appear during application linkage:
```
libucx.a(src_libibverbs_la-neigh.o): In function `neigh_set_src':
(.text+0x10ed): undefined reference to `nl_addr_build'
libucx.a(src_libibverbs_la-neigh.o): In function `neigh_get_ll':
(.text+0x112d): undefined reference to `nl_addr_get_len'
libucx.a(src_libibverbs_la-neigh.o): In function `neigh_get_ll':
(.text+0x113d): undefined reference to `nl_addr_get_binary_addr'
libucx.a(src_libibverbs_la-neigh.o): In function `neigh_free_resources':
(.text+0x117e): undefined reference to `rtnl_neigh_put'
libucx.a(src_libibverbs_la-neigh.o): In function `neigh_free_resources':
(.text+0x1194): undefined reference to `nl_addr_put'
libucx.a(src_libibverbs_la-neigh.o): In function `neigh_free_resources':
(.text+0x11aa): undefined reference to `nl_addr_destroy'
libucx.a(src_libibverbs_la-neigh.o): In function `neigh_free_resources':
(.text+0x11c0): undefined reference to `nl_addr_destroy'
```
It is needed to add either `–lnl` or `lnl-3` option (depending on which netlink library is present on the machine) to the application compilation string. In the latter case `-lnl-route-3` may be needed as well. 

3. If some of the following errors appear during application linkage:
```
../../install/lib/libucx.a(libuct_la-cma_md.o): In function `uct_cma_query_md_resources':
/labhome/mikhailb/wgit/ucx-tmp/src/uct/sm/cma/cma_md.c:26: undefined reference to `process_vm_writev'
../../install/lib/libucx.a(libuct_la-cma_ep.o): In function `uct_cma_ep_put_zcopy':
cma_ep.c:(.text+0x210): undefined reference to `process_vm_writev'
../../install/lib/libucx.a(libuct_la-cma_ep.o): In function `uct_cma_ep_get_zcopy':
```
Then, most probably, the final application is being linked with the UCX library on different machine than where UCX was built. In this case it is worth to consider building UCX with some options disabled (for better portability), like:  
```
$ make distclean && ./autogen.sh && ./contrib/configure-release --prefix=${PWD}/install --disable-numa --without-xpmem --disable-cma && make install -j20
```
Then steps 2 and 3 from Howto section need to be repeated. 

