## Disclosure
_You are registering for an open public standards setting discussion and development meeting of UCF.  The discussions that take place during this meeting are intended to be open to the general public and all work product derived therefrom shall be made widely and freely available to the public.  All information including exchange of technical information shall take place during open sessions of this meeting and UCF will not sponsor or support any private working group, standards setting or development sessions that may take place during this meeting.  Your participation in any non-public interactions or settings during this meeting are outside the scope of UCF's intended open-public meeting format._

## Dates
Nov 30 - Dec 3 (4 days)

## Free registration for the event
Register [here](https://forms.gle/gTQkTHvt81chD3C36)

## Location
Virtual - ZOOM (Zoom link to be provided)

## Agenda (USA Central time zone)
| Date  | Time        | Topic                                                              | Speaker/Moderator|
|-------|-------------|--------------------------------------------------------------------|------------------|
| 11/30 | 08:00-09:00 | <details><summary>UCF State of the Union</summary><p><sub>Unified Communication Framework (UCF) - Collaboration between industry,laboratories, and academia to create production grade communication frameworks and open standards for data-centric and high-performance applications.  In this talk we will present recent advances in development UCF projects including Open UCX, Apache Spark UCX as well incubation projects in the area of SmartNIC programming, benchmarking, and other areas of accelerated compute.</sub></p></details>                                           | <details><summary>Gilad Shainer, Nvidia</summary><p><sub>Gilad Shainer serves as senior vice-president of marketing for Mellanox networking at NVIDIA, focusing on high- performance computing, artificial intelligence and the InfiniBand technology. Mr. Shainer joined Mellanox in 2001 as a design engineer and later served in senior marketing management roles since 2005. Mr. Shainer serves as the chairman of the HPC-AI Advisory Council organization, the president of UCF and CCIX consortiums, a member of IBTA and a contributor to the PCISIG PCI-X and PCIe specifications. Mr. Shainer holds multiple patents in the field of high-speed networking. He is a recipient of 2015 R&D100 award for his contribution to the CORE-Direct In-Network Computing technology and the 2019 R&D100 award for his contribution to the Unified Communication X (UCX) technology. Gilad Shainer holds a MSc degree and a BSc degree in Electrical Engineering from the Technion Institute of Technology in Israel.</sub></p></details> <details><summary>Pavel Shamis (Pasha), Arm </summary><p><sub>Pavel Shamis is a Principal Research Engineer at Arm. His work is focused on co-design software, and hardware building blocks for high-performance interconnect technologies, development of communication middleware, and novel programming models. Prior to joining ARM, he spent five years at Oak Ridge National Laboratory (ORNL) as a research scientist at Computer Science and Math Division (CSMD). In this role, Pavel was responsible for research and development multiple projects in high-performance communication domains including Collective Communication Offload (CORE-Direct & Cheetah), OpenSHMEM, and OpenUCX. Before joining ORNL, Pavel spent ten years at Mellanox Technologies, where he led Mellanox HPC team and was one of the key drivers in the enablement Mellanox HPC software stack, including OFA software stack, OpenMPI, MVAPICH, OpenSHMEM, and other. Pavel is a board member of UCF consortium and co-maintainer of Open UCX. He holds multiple patents in the area of in-network accelerator.  Pavel is a recipient of 2015 R&D100 award for his contribution to the development CORE-Direct in-network computing technology and the 2019 R&D100 award for the development of Open Unified Communication X (Open UCX) software framework for HPC, data analytics, and AI.</sub></p></details>  |
|       | 09:00-10:00 | <details><summary>GPU memory support</summary><p><sub>Seamless support of GPU buffers communication introduces yet another dimension for designing optimal data transfer protocols. In this talk we will have open discussion about outstanding issues and challenges, including out-of-box performance, PCI topology support, rendezvous protocols, memory type cache and memory hooks, and more. </sub></p></details>  | <details><summary>Yossi Itigin, Nvidia</summary><p><sub>Yossi Itigin is a UCX team lead at NVIDIA, focuses on high-performance communication middleware, and a maintainer of OpenUCX project. Prior to joining NVIDIA, Mr. Itigin spent nine years at Mellanox Technologies in different technical roles, all related to developing and optimizing RDMA software. </sub></p></details>   |
|       | 10:00-11:00 | UCX ROCM Plans                                                   | Sourav Chandra, AMD |
|       | 11:00-11:45 | <details><summary>RDMA-CORE: DMA-BUF based GPU RDMA Support</summary><p><sub> The capability of using GPU memory in RDMA operations (a.k.a GPU Direct RDMA) is important for scale-out configuration of GPU computation. In this talk, a dma-buf based approach is presented to enable such capability in the upstream Linux kernel and user space rdma-core libraries.</sub></p></details> | <details><summary>Jianxin Xiong, Intel</summary><p><sub>Jianxin Xiong works for Intel. His experience covers various layers of interconnection software stack, such as RDMA drivers in Linux kernel, RDMA device virtualization, Open Fabric Interface, DAPL, Tag Matching Interface, and MPI. His current focus is GPU/accelerator scale-out with RDMA devices.</sub></p></details> |
|       | 11:45-12:45 | <details><summary>UCX for Apache Spark</summary><p><sub>Utilizing accelerators in Apache Spark presents opportunities for significant speedup of ETL, ML and DL applications. In this talk i’ll describe acceleration of Spark data shuffle across network and GPU accelerators using UCX library. Will show our existing solutions on speeding up host-to-host data transfer, using one-sided communications, device-to-device acceleration for Rapids Spark using tag API, and our roadmap to unify these two solutions.</sub></p></details>                                                    | <details><summary>Peter Rudenko, Nvidia</summary><p><sub>Peter Rudenko is a software engineer in High Performance Computing team, focusing on accelerating data intensive applications, developing UCX communication library and various big data solutions.</sub></p></details>   |
|       | 12:45-13:45 | UCX Python - Dask/RAPIDS                         | Ben Zaitlen, NVIDIA, Peter Entschev, NVIDIA, Matthew Baker, ORNL|
|       | |                                                     |   |
| 12/01 | 08:00-09:00 | UCF - Future directions                                            | Steve Poole, Los Alamos National Laboratory   |
|       | 09:00-10:00 | <details><summary>UCP Protocols v2</summary><p><sub>In order to achieve out-of-box performance, UCX must select the optimal protocol for the given scenario, considering factors such as buffer length, memory locality, and data layout. In this talk we will present and discuss the next version of protocol selection mechanism, and make sure it will be able to handle that task.</sub></p></details>                                               | <details><summary>Yossi Itigin, Nvidia</summary><p><sub>Yossi Itigin is a UCX team lead at NVIDIA, focuses on high-performance communication middleware, and a maintainer of OpenUCX project. Prior to joining NVIDIA, Mr. Itigin spent nine years at Mellanox Technologies in different technical roles, all related to developing and optimizing RDMA software.</sub></p></details>   |
|       | 10:00-11:00 | <details><summary>UCP Active messages API</summary><p><sub>Active messages is a common messaging interface for various PGAS (Partitioned Global Address Space) APIs/libraries. In this talk will give an overview of the existing UCP active messaging API, including recently introduced rendezvous protocol capabilities.</sub></p></details>                                        | <details><summary>Mikhail Brinskii, Nvidia</summary><p><sub>Active messages is a common messaging interface for various PGAS (Partitioned Global Address Space) APIs/libraries. In this talk will give an overview of the existing UCP active messaging API, including recently introduced rendezvous protocol capabilities.</sub></p></details> |
|       | 11:00-12:00 | UCX development in Huawei                                          | Alex Margolin, Huawei  |
|       | 12:00-13:00 | Open Smart NIC API - State of the Union                            | Steve Poole, Los Alamos National Laboratory |
|       | |                                                     |   |
| 12/02 | 08:00-09:00 | BlazingSQL with UCX                                                  | Rodrigo Aramburu & Felipe Aramburu, BlazingSQL |
|       | 09:00-10:00 | Charm++ with UCX                                                   | Nitin Bhat, Charmworks |
|       | 10:00-10:30 | MPICH/UCX Update                                                   | Ken Raffenetti ,Argonne National Laboratory  |
|       | 10:40-11:40 | UCX counters in [Score-P](https://www.vi-hps.org/projects/score-p/) and [Vampir](https://vampir.eu/)| Shuki Zanyovka, Huawei |
|       | 11:40-12:40 | Unified Communication Datatypes - State of the Union               | Pavan Balaji, Argonne National Laboratory |
|       | 12:40-13:00 | <details><summary>Arm IP building blocks and standards for SmartNIC</summary><p><sub>This talk describes the building-blocks available from Arm for modern SmartNICs/DPUs along with relevant standards enabling operating systems to boot on Arm-based SmartNICs without modification. Support for interfaces like CXL in Arm IP that targets future SmartNIC architectures is also discussed.</sub></p></details> | <details><summary>Kshitij Sudan, Arm</summary><p><sub>Kshitij the Technical Assistant to the GM of Arm’s Infrastructure business unit. He is a systems architect and focuses on enabling Arm customers targeted different market segments using Arm IP. Kshitij holds a PhD in computer architecture from University of Utah.</sub></p></details>  |
|       | |                                                     |   |
| 12/03 | 08:00-09:00 | <details><summary>UCC: Design and Implementation of Next Generation Collectives Library</summary><p><sub>UCC is a community-driven effort to develop collective API and library implementation for applications in various domains, including High-Performance Computing, Artificial Intelligence, Data Center, and I/O. Over the last few months, the UCC WG group has met weekly to develop the UCC specification. In this talk, I will highlight some of the design principles of the UCC v1.0 specification. I will also share the status of UCC implementation and upcoming plans of the working group. Further, we will share results from the experimental implementation - XCCL, which has helped make an informed decision regarding UCC interfaces and semantics.</sub></p></details>| <details><summary>Manjunath Gorentla Venkata, Nvidia</summary><p><sub>Manjunath Gorentla Venkata is an HPC software architect at NVIDIA. His focus is on programming models and network libraries for HPC systems. Previously, he was a research scientist and the Languages Team lead at Oak Ridge National Laboratory. He's served on open standards committees for parallel programming models, including OpenSHMEM and MPI for many years, and he is the author of more than 50 research papers in this area. Manju earned Ph.D. and M.S. degrees in computer science from the University of New Mexico.</sub></p></details> |
|       | 09:00-09:30 | One-to-many UCT transports, part I: Shared-memory                  | Alex Margolin, Huawei |
|       | 09:30-10:00 | One-to-many UCT transports, part II: Multicast                      | Morad Horany, Huawei |
|       | 10:00-11:00 | Until UCC is available - UCG status update                         | Alex Margolin, Huawei |
|       | 11:00-11:45 | RDMA-CORE Linux kernel and user space updates                      | Jason Gunthorpe, Nvidia |
|       | 11:45-12:45 | Scaling Facebook's Deep Learning Recommender Model (DLRM) with UCC/XCCL | Josh Ladd, Nvidia & Srinivas, Facebook |
|       | 12:45-13:30 | Open Smart NIC API - OpenSHMEM I/O Extensions for Fine-grained Access to Persistent Memory Storage | Megan Grodowitz, Arm |
|       | |                                                     |   |
<!---
>> * UCX: "State of the Union" (1h), Gilad, Pasha
>> * UCX for Spark (1h), Yossi
>> * GPU memory support (1h), Yossi
>> * UCP Protocols v2 (1h), Yossi
>> * UCP Active messages API (1h), Yossi
>> * ROCM + UCX Plans (1h), AMD
>> * UCX counters in [Score-P](https://www.vi-hps.org/projects/score-p/) and [Vampir](https://vampir.eu/) (1h), Shuki
>> * UCX development in Huawei (30m), Alex
>> * UCX/Charm++ MPI updates (1h), Nitin Bhat, Charmworks
>> * MPICH/UCX Update (30m), Ken Raffenetti (ANL)

> ### UCC Agenda
> **(WG prefers either Tuesday/Dec1 or Thursday/Dec 3 for UCC related discussion)**
>> * UCC Overview and current status (45 min) (Manju)

> * Other UCC related topics
>  * Support for GPUs
>  * What is needed to support DPUs ? (TBD) (TBD)
>  * How are we doing for ML/DL related workloads ? (TBD) (TBD)
>  * Implementation related discussion (TBD)(TBD)
>>  * One-to-many UCT transports, part I: Shared-memory (1h), Alex
>>  * One-to-many UCT transports, part II: Multicast (1h), Morad
>>  * Until UCC is available - UCG status update (1h), Alex

>> ### UCX-Py
>> * UCX-Py Overview and roadmap (30-45 min) (Someone from RAPIDS Team)
>> * BlazingSQL with UCX

> Other potential topics 
> * Support for GPUs (TBD) (TBD)

>> ### UCD Agenda
>>* UCD: "State of the Union" (1h), Pavan

>> ### OpenSNAPI Agenda
>> * OpenSNAPI - State of the Union, 1h (Steve Poole)
>> * OpenSNAPI research update: "OpenSHMEM I/O Extensions for Fine-grained Access to Persistent Memory Storage", Megan Grodowitz, Arm (45min)
>> * "Arm IP building blocks and standards for SmartNICs", Kshitij Sudan, Arm (45min)

> ### HPCA Agenda
> * TBD:

> ### Open RDMA
> * RDMA-Core State of the Union by Jason G.
---!>
