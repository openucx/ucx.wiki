# UCP


### Context and objects
* high level comm_ctx_t
    * contains multiple low-level comm_ctx_t-s
* high level ep_t
    * contains multiple low-level ep_t-s
    * api to retrieve the low-level endpoints

### Ordering semantics
* RMA,AMO,AM - no order, tag matching - order guaranteed. 
* Support special FENCE operation (not as a flag)

### Active message
* might spawn on a thread.

### MPI Tag Matching strategies
* Tag matching in high-level, will use AM from low-level.

### Data specification
* contiguous data (no lkey required)
* non-contig data with strides and hierarchy, but without memory key
* stream on both send and tag matched receive
* atomic supports only "inline" data

### Control over type of user transport
* In low level, user would have control over transport
* In high level, library would select best transport (according to configuration)

### Connection establishment
* In high-level/mid-level, there will be logic to use one transport to wireup another.
