Release to do list:

1. Define API freeze date
* Second week of April.

2. Feature freeze:
* The first week of May

3. UCX release date (early May)
* May 31

4. Specification release - draft 1.0
* May 31. 

4. Mechanics for the release branch management (gatekeepers, review procedure, etc.)

* The release branch 1.0 will be created as a part of feature freeze
* Review and gatekeepers procedures the same as master

5. Besides the unit testing what kinda distributed testing we are planning ? 
CPU: x86 (Intel/AMD), Power, ARM
OS: TBD 
Organizations:
* CMA/KNEM/IB - Mellanox (covers x86/Power/ARM unit testing ). Unit (x86/power/arm), Open MPI MTT/OSHMEM (x86 only)
* UGNI/XPMEM - ORNL (Unit) - Unit ORNL SHMEM (Cray), Maybe OpenMPI (Cray)
* AMD - Some testing small scale (x86 AMD platform) - Unit, Open MPI MTT
* ARM - Unit testing, maybe OpenMPI MTT (armv8)
* LANL - ?
* UT - SHMEM reference testing
* ANL - MPICH-master basic testing on InfiniBand x86/Intel

Notes: Mellanox is running on 128 node cluster. ORNL couple of hundred nodes (depends on availability)

7. What combinations of user level libraries will be tested ?
OpenMPI, MPICH, OSHMEM, ORNL SHMEM

8. Feature and API checklist  
- [ ] #1331 UCP wait interface.

