### UCX Hackathon 2019
Information about the event can be found [here](https://github.com/openucx/ucx/wiki/UCF-Hackathon-2019) 

### Download and Install latest stable [release v1.8.0](https://github.com/openucx/ucx/releases/download/v1.8.0/ucx-1.8.0.tar.gz)

```console
$ wget https://github.com/openucx/ucx/releases/download/v1.8.0/ucx-1.8.0.tar.gz
$ tar xzf ucx-1.8.0.tar.gz
$ cd ucx-1.8.0
$ ./contrib/configure-release --prefix=$PWD/install
$ make -j8 install
```
API documentation: [PDF](https://github.com/openucx/ucx/wiki/api-doc/v1.7/ucx-v1.7.pdf)  [HTML](http://openucx.github.io/ucx/api/v1.7/html/index.html)  

### UCX API examples
   https://github.com/openucx/ucx/tree/master/test/examples
  
### Running UCX
   [[UCX internal performance tests|Performance measurement]]  
   [[OpenMPI and OpenSHMEM with UCX|OpenMPI-and-OpenSHMEM-installation-with-UCX]]  
   [[MPICH with UCX|MPICH-Installation-with-UCX]]

### Major Release schedule 2019

   * v1.6.0 - ~~April~~ ~~June~~ ~~July '19~~ Done
   * v1.7.0 - ~~January '20~~ Done
   * Tentative 1.7.1 if 1.8.0 released delayed. [List](https://github.com/openucx/ucx/wiki/v1.7.1-candidates) of PRs to back-port.
   
   ![](https://github.com/openucx/ucx/wiki/diagrams/annual_release_schedule.png)

### Major Release schedule 2020 (Tentative)

| Version  | Branch    | Release     |Tentative Features |
|----------|-----------|-------------|-------------------| 
| 1.8.0    | January   | March       | Symbol versions, UCT API freeze |
| 1.9.0    | May       | July        | Stable Java       |
| 1.10.0   | September | November    | Stable Python.    |

### Documentation
   [Slides](http://www.openucx.org/wp-content/uploads/2015/08/UCX_OpenSHMEM_2015.pdf)       
   [[High Level Design]]  
   [[Infrastructure and Tools]]  
   [Github Pages](http://openucx.github.io/ucx) - Documentation, FAQ

### UCX Community
   [[UCF Workshop 2018]]  
   [[Guidance for contributors]]  
   [[UCX Testing Procedure]]  
   [[Bi-Weekly conference call]]  
   [[Organizations|Participating-organizations]]  