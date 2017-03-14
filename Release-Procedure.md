Release to do list:

1. Define API freeze date
* Second week of April.

2. UCX release date (early May)
* May 31

3. Specification release ?
* Draft 1.0 release in May. 

4. Define the mechanics for the release branch management (gatekeepers, review procedure, etc.)

* Create release branch 1.0 on the feature freeze - first week of May
* Review / gatekeepers - the same as master 

5. Besides the unit testing what kinda distributed testing we are planning ? CPU architectures, OSes, Versions of MOFED, UGNI, etc.
Organization doing testing - LANL (IB, OPA ?), ORNL (gemini, aries), Mellanox (x86/Power/ARM on MOFED)

* CMA/KNEM/IB - Mellanox (covers Power/ARM unit testing ). Unit, Open MPI MTT/OSHMEM
* UGNI/XPMEM - ORNL (Unit) - Unit ORNL SHMEM, Maybe OpenMPI
* AMD - Some testing small scale (x86 AMD platform) - Unit, Open MPI MTT
* ARM - Check if we can use OpenMPI MTT - Unit
* LANL - ?
* UT - SHMEM reference testing
* ANL - MPICH-master basic testing on InfiniBand x86/Intel

Mellanox is running on 128 nodes
ORNL couple of hundred nodes (depends on availability)

7. What combinations of user level libraries will be tested ? (OpenMPI, MPICH, OSHMEM)