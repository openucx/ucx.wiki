The Rendezvous protocol is currently supported for a case where both sender and receiver sides use contigious datatypes. 
This protocol will be triggered starting a message size which is set using the UCX_RNDV_THRESH environment parameter and can be changed by the user.

If the UCX_RNDV_THRESH value is set to 'auto', UCX will calculate the threshold (i.e. message size from which to start using the rendezvous protocol) on its own.
UCX does this by finding the message size at which rendezvous and eager_zcopy get the same latency. Starting this message size (rndv_thresh), rndv's latency would be lower and the reached bandwidth would be higher.

* The latency function for eager_zcopy is:
```
[ reg_cost.overhead + size * md_attr->reg_cost.growth +  max(size/bw , size/bcopy_bw) + overhead ]
```

* The latency function for Rendezvous is:
```
[ reg_cost.overhead + size * md_attr->reg_cost.growth + latency + overhead +
  reg_cost.overhead + size * md_attr->reg_cost.growth + overhead + latency +
  size/bw + latency + overhead + latency ]
```

Isolating the 'size' parameter yields the rndv_thresh.

```
rndv_thresh = ((2 * iface_attr->overhead) + (4 * iface_attr->latency) + md_attr->reg_cost.overhead) /
               (ucs_max((1.0 / iface_attr->bandwidth),(1.0 / context->config.ext.bcopy_bw)) -
                md_attr->reg_cost.growth - (1.0 / iface_attr->bandwidth));
```

In case the curves of 'eager_zcopy' latency and 'rendezvous' latency don't meet, the threshold will be set to the value of 
the UCX_RNDV_THRESH_FALLBACK environment parameter.