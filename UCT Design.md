# UCT
A low level transport API.

### Transport
The library will contain an abstraction layer called "transport" or "tl". It enables the support of different types of hardware with single API.
There are multiple functions in the API, for each type of operation and data layout.

### Communication primitives
* Remote memory access:
  * put
  * get
* Remote memory atomics:
  * add
  * fetch-and-add
  * swap
  * compare-and-swap
  * 32/64 bit arguments
* Active message

### Context and communication objects
* All objects are allocated by the library and API returns a handle
* Global context - `uct_context_h` 
    * "application context"
    * initializes communication resources
    * holds all protection domains used fo memory registrations
    * can add extra space to the structure for user data
* Resource - `uct_resource_desc_t`
    * Describes a communication resource
    * A specific transport running on a specific device
    * Has distinctive properties such as bandwidth, latency, message rate
* Interface - `uct_iface_h`
    * "communication context"
    * uses specific resource (transport and device)
    * network resources
    * all network operations are per context, including quiet
    * can progress independently
    * has unique network address
    * remote endpoints must connect to it independently
    * dispatches active message
* Protection domain - `uct_pd_h`
    * every interface runs on specific protection domain
    * multiple interfaces can shared a protection domain
    * memory registration happens withing a specific protection domain
* Endpoint - `uct_ep_h`
    * has specific destination
    * examples:
        * RC: a qp
        * UD: address handle, reliability state
        * DC: address handle
        * Shared memory: Mapped segment
    * performs RMA to any virtual addresses which was registered within the protection domain on which the remote interface is running.
    * multiple interfaces can connect to the same interface, each one with different endpoint.
    * when endpoint is created, it's still unconnected
    * an endpoint can connect to a remote address - either to endpoint address or network address (both are blobs)

### Ordering semantics
* based on endpoint/transport configuration and capabilities. 
* ordering property is exposed to the upper layer.
* a *fence* operation to insert order enforcement

### Completion Semantics
There are 2 types of completion a "local completion" and a "remote completion".

* *Remote completion*: Remote side has performed the operation.  
There is no way to track a remote completion of a particular operation. It's only possible to wait for the remote completion of all operations issues so far, using a blocking/non-blocking flush.
The exact semantics of remote completion depend on the transport and exposed as part of its capabilities. For example
   * RMA: Remote memory has been written / data has been scheduled on PCI bus.
   * AM: Remote callback has started / completed
* *Local completion*: User buffer can be reused. 
   * Explicit non-blocking: User will accept a handle, and the completion will be signaled on this handle.
   * Implicit non-blocking: User will not request a handle, and the local completion would be implied by remote completion.
   * Option to specify send completion callback. The callback thread safety semantics are same as network AM handler. After it's called, the handle will be release by the library.

### Operation handle allocation

Communication API will look like this:

`ucs_status_t uct_OPERATION(... , uct_req_h *req_p, uct_completion_cb_t cb)`

For example:
```
ucs_status_t uct_ep_put_short(uct_ep_h ep, void *buffer, unsigned length,
                              uint64_t remote_addr, uct_rkey_t rkey,
                              uct_req_h *req_p, uct_completion_cb_t cb)
```

* **req_p** - Pointer to a request handle. If non-NULL, the function is allowed to
 use "explicit non-blocking".
* **cb** - Pointer to callback function which will be called upon local completion. Ignored if NULL, in that case need to use test/wait to get local completion.
* Possible return values:
   * *UCS_OK* - Operation is completed locally and buffer can be reused. No request handle is returned and callback parameter is ignored.
   * *UCS_INPROGRESS* - The operation has started, will complete in the future. If req_p != NULL, request handle is saved in *req_p. If cb != NULL, the callback will be called when local completion is known. In that case, the handle will be released after the callback is called. 

* Request (handle) is released by the library after callback is called, or test/wait returns success.
 
Usage example:

```
p_request *req;
rc=api_call(..., &req);
if (0 != rc) {
	if (rc > 0) {
		api_wait(&req)
	} else {
		return rc;
	}
}
/* message was sent */
```

During initialization, user will state how much room to reserve in request structure. When high-level uses tl, it adds the size of its own private data to the required size. eventually tl would manage the request descriptors.

*Optimization requirement*  
Transport layer would have am_send() which sends from already-existing buffer which was been filled by the user/high level. Then the upper layer can pack the constant-size header directly to the network buffer.

*Ordering*  
Callback is triggered by lowest level interface. transport may be not-locally-ordered (which means completion for X does not imply local completion for 0..X-1). Therefore the high-level/user might want to put a callback for every fragment. In addition there would be a separate fence operation.

### Active messages

* User would specify whether his callback is thread safe or not. If not, the transport would have to call it only during API's call, and not from progress thread, if such exists.
* Transport says how many "tag bits" it supports. It can be 0, which means the transport does not support distinct callbacks, but only one. This would be the case for transports which do not want/support of passing tag in addition to AM data.
* Either return handle to reply operation, or call send API explicitly (but don't trigger progress). Need a mechanism which is efficient enough to implement higher level protocols without locks.
* Not allowed to do long computation/call progress. must avoid recursion. Size is limited. The callback is allowed to keep the data and release it later (e.g unexpected tags)

### Progress Semantics
* There will be explicit progress function.
* RMA and AMO operations does not require explicit call to progress. If the transport does not support HW RMA/AMO, it should use progress thread to emulate it in SW.

### Thread safety
* All API functions should be thread safe
* Interface (`uct_iface_h`) can progress independently from different threads.
* During compile time, could specify one of following:
    * Not thread safe
    * Coarse grained lock (per-context)
    * Fine-grained locks (do best effort to progress same context from multiple threads)
* Thread safety of data structures:
    * Every data structure will have non-thread-safe version
    * Some data structures will have also thread-safe-version
    * During compile time, if it's not "fine-grained", the thread-safe-version will be downgraded to non-thread-safe.
    * When using data structure, the developer may use thread-safe version as part of fine-grained-locking version.
    * In order to decide in runtime (ala MPI_Thread_init):
        * Option1: load alternative library versions (e.g -mt)
        * Option2: add runtime check for every lock/atomic

### Memory handling
* Protection domain will have mmap/munmap-like support. Maybe need to add priority to define order of allocation/registration of same memory with multiple transports.
* The output from mmap() will be a local memory key - `uct_lkey_t`.
* In order to allow remote access to a memory region, the user has to get a packed rkey and send it over using and out-of-band mechanism. The packet rkey buffer is obtained by providing the lkey.
* The side which performs the RMA unpacks the buffer, and gets an `rkey_bundle_t`, which contains the rkey as `uct_rkey_t`, and an opaque pointer used to track it resource usage.
* The rkey can be used directly for RMA. 
* A protection domain may choose to cache registrations, to lower their overhead, or take advantage of on-demand-paging mechanisms.
* There will be function which can figure out correct order to register memory with multiple transports.

### Data specifications
1. short - inline:
    * buffer, length. 
    * exposes the maximal supported inline size.
    * transport must guarantee a minimal size of \<CONSTANT\> bytes, defined in compile time. About 40 bytes.
    * not supported by get()
* bcopy:
    * buffer, length
    * data is copied-out to a bounce buffer
    * size limit is defined by bounce buffer size
* stream:
    * user provides a functions which packs data directly to network buffer. for get(), it unpacks.
* zcopy:
    * buffer, length, local key (`uct_lkey_t`)
    * data must be sent as zero copy.
    * local key must be valid
* single-dimension scatter/gather - iovec (can be either local or remote)
    * iovec element has: pointer, length, stride, count, key / iovec+len
    * the key should have been obtained from mmap functions.
    * transport exposes its max number of entries in the iovec
    * IB implementation note: tl will post umr-s in correct order as needed, with temporary memory keys.
* atomics - pass the arguments directly without local key, since cost of copying the result is negligible.

### Connection establishment
* Transport supports: 
    * `create_ep(iface) -> uct_ep_t` - local operation
    * `connect_ep_to_ep(uct_ep_t, remote_iface_addr, remote_ep_addr)` - both sides have to call it - most likely local operation.
    * `connect_ep_to_iface(uct_ep_t, remote_iface_addr)` - optional by transport capabilities - one sided - it's enough one side would call it.
    * Transport exposes what it supports by setting function pointers to non-NULL
    * UD would start first with connect_ep_to_iface(), which may "miss" the other side of connection, and would be "upgraded" to connect_ep_to_ep() which uses remote_index.
    * DC would ideally use only connect_to_iface() and maybe also be upgraded by UD.
    * upper layer does not really has to know who is the sender. Only for tag matching, and in that case we already pack sender rank number.
* It's possible to create multiple endpoints on same network context, and connect them to multiple endpoints of same destination network context. each local endpoint will have unique "index"/"tag" which is part of the address. this information would be exchanged as part of remote_ep_addr_blob.

### RTE
* will not be part of the API. a user may use RTE to provide UCT the address blobs to connect to.
* callback table
* point-to-point semantics (active messages)
* consider runtimes: slurm, alps, orte, stci, hydra, lsf, torque, sge, ssh, rsh, oracle grid engine, pmi-x

### See also:
* [[IB transports|IBDesign]]
