When you see UCX error looking like `UCX ERROR mlx5dv_xxx(...) failed` in many cases this means error reported by FW.
Every such error has syndrome code that allows to precisely identify the error cause.

Currently the only way to retrieve this syndrome code is enabling dynamic debug in mlx5 driver.
Here is how to do this:
1. `echo 'func mlx5_cmd_check +p' | sudo tee /sys/kernel/debug/dynamic_debug/control` - enable dynamic debug
1. `sudo dmesg -c > /dev/null` - clear dmesg 
1. Run the reproducer that yields the error
1. `dmesg > dmesg.log` - capture dmesg, it should contain the syndrome code of failed DEVX command
1. `echo 'func mlx5_cmd_check -p' | sudo tee /sys/kernel/debug/dynamic_debug/control` - disable dynamic debug
1. Upload dmesg.log to the gihub issue for further analysis

References:
* https://www.kernel.org/doc/html/v4.19/admin-guide/dynamic-debug-howto.html    