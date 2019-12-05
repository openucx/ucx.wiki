### Setting the transports to use
**`UCX_TLS`** variable controls the transports to use.  
More than one transport can be specified, for example: `UCX_TLS=rc,self,sm`.  
> **NOTE**
> In addition to the built-in transports it's possible to use aliases which specify multiple transports.  
> Using a `\` prefix before a transport name treats it as an explicit transport name rather than an alias.  

### List of main transports and aliases
<table>
<tr><td>all</td><td>use all the available transports.</td></tr>
<tr><td>sm</td><td>all shared memory transports.</td></tr>
<tr><td>shm</td><td>same as "sm".</td></tr>
<tr><td>ugni</td><td>ugni_rdma and ugni_udt.</td></tr>
<tr><td>rc</td><td>RC (=reliable connection), and UD (=unreliable datagram) for connection bootstrap.
<br/>"accelerated" transports are used if possible.</td></tr>
<tr><td>ud</td><td>UD transport, "accelerated" is used if possible.</td></tr>
<tr><td>dc</td><td>DC - Mellanox scalable offloaded dynamic connection transport</td></tr>
<tr><td>rc_x</td><td>Same as "rc", but using accelerated transports only</td></tr>
<tr><td>rc_v</td><td>Same as "rc", but using Verbs-based transports only</td></tr>
<tr><td>ud_x</td><td>Same as "ud", but using accelerated transports only</td></tr>
<tr><td>ud_v</td><td>Same as "ud", but using Verbs-based transports only</td></tr>
<tr><td>tcp</td><td>TCP over SOCK_STREAM sockets</td></tr>
<tr><td>rdmacm</td><td>Use RDMACM connection management for client-server API</td></tr>
<tr><td>sockcm</td><td>Use sockets-based connection management for client-server API</td></tr>
<tr><td>cuda_copy</td><td>Use cu\*Memcpy for host<->cuda device self transfers but also to detect cuda memory</td></tr>
<tr><td>gdr_copy</td><td>Use GDRcopy library for host<->cuda device self transfers</td></tr>
<tr><td>cuda_ipc</td><td>Use CUDA-IPC for cuda device<->device transfers over PCIe/NVLINK</td></tr>
<tr><td>rocm_copy</td><td>Use for host-rocm device transfers</td></tr>
<tr><td>rocm_ipc</td><td>Use IPC for rocm device-device transfers</td></tr>
<tr><td>self</td><td>Loopback transport to communicate within the same process</td></tr>
</table>
 
For example:
- `UCX_TLS=rc` will select rc and ud
- `UCX_TLS=rc,cm` will select rc, ud, and cm
- `UCX_TLS=\rc,cm` will select rc and cm

### Setting the devices to use

In order to specify the devices to use for the run, please use the following environment parameters:  
* **`UCX_NET_DEVICES`** for specifying the network devices. For example: `mlx5_1:1` , `mlx5_1:1` `GEMINI`.  
* **`UCX_SHM_DEVICES`** for specifying the shared memory devices. The only available device is `memory`.  
* **`UCX_ACC_DEVICES`** for specifying the acceleration devices. For example: `gpu0`.  

The following command line will use the rc_x and sysv transports, and their corresponding devices will be mlx5_0:1 and memory.  
`mpirun -mca pml ucx -x UCX_TLS=rc_x,sysv -x UCX_NET_DEVICES=mlx5_0:1 ...`

This way, for instance, making the choice for the HCA to use doesn't affect the devices used for the shared memory UCTs.

If one or more of these environment variables are not set, their default values will be used.   
The current default for each of them is 'all', which means to use all available devices and all available transports.

The following command shows the default values of these (as well as all other) environment parameters:  
`$ ./bin/ucx_info -f`

For these specific ones:  
$ `./bin/ucx_info -f | grep DEVICES`  
`UCX_NET_DEVICES=all  `  
`UCX_SHM_DEVICES=all  `  
`UCX_ACC_DEVICES=all  `  