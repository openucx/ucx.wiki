### UCF 2023 annual meeting and workshop
[10th Annual UCF workshop](https://github.com/openucx/ucx/wiki/10th-Annual-UCF-Workshop-and-Annual-Meeting-2024)


Links to previous events:  
[2023/9th annual meeting](https://github.com/openucx/ucx/wiki/9th-Annual-UCF-Workshop-and-Annual-Meeting-2023)
[2022/8th annual meeting](https://ucfconsortium.org/annual-meeting/annual-meeting-2022/),
[2021/7th annual meeting](https://github.com/openucx/ucx/wiki/7th-Annual-UCF-Workshop-and-Annual-Meeting-2021),
[2020/6th annual meeting](https://github.com/openucx/ucx/wiki/UCF-Virtual-Workshop-2020),
[2019/5th annual meeting](https://github.com/openucx/ucx/wiki/UCF-Hackathon-2019),
[2018/4th annual meeting](https://github.com/openucx/ucx/wiki/UCF-Workshop-2018),
[2017/3rd annual meeting](https://github.com/openucx/ucx/wiki/UCX-Hackathon-2017),
[2016/2nd annual meeting](https://github.com/openucx/ucx/wiki/UCX-Hackton-2016),
[2015/1st annual meeting](https://github.com/openucx/ucx/wiki/UCX-F2F-Meeting---August-2015).

### Download and Install latest stable [release v1.15.0](https://github.com/openucx/ucx/releases/download/v1.15.0/ucx-1.15.0.tar.gz)

```console
$ wget https://github.com/openucx/ucx/releases/download/v1.15.0/ucx-1.15.0.tar.gz
$ tar xzf ucx-1.15.0.tar.gz
$ cd ucx-1.15.0
$ ./contrib/configure-release --prefix=$PWD/install
$ make -j8 install
```
API documentation: [PDF](https://openucx.github.io/ucx/api/v1.15/ucx-v1.15.pdf)  [HTML](https://openucx.github.io/ucx/api/latest/html/index.html)  

### UCX API examples
   https://github.com/openucx/ucx/tree/master/examples
  
### Running UCX
   [[UCX internal performance tests|Performance measurement]]  
   [[OpenMPI and OpenSHMEM with UCX|OpenMPI-and-OpenSHMEM-installation-with-UCX]]  
   [[MPICH with UCX|MPICH-Installation-with-UCX]]
   
  <!--- ![](https://github.com/openucx/ucx/wiki/diagrams/annual_release_schedule.png)) --->

### Major Release schedule 2021 (Tentative)

| Version  | Branch (no new features accepted)  | Release       | Release Managers | 
|----------|------------------------------------|---------------|------------------|
| 1.12.0   | October                            | November      | [@tonycurtis](https://github.com/tonycurtis) [@brminich](https://github.com/brminich) |
| 1.12.1   |                                    | March 2022    | [@tonycurtis](https://github.com/tonycurtis) [@brminich](https://github.com/brminich) |
| 1.13.0   | April                              | May 2022      | [@edgargabriel](https://github.com/edgargabriel) [@evgeny-leksikov](https://github.com/evgeny-leksikov) |
| 1.14.0   | June                               | July  2022    |
| 1.15.0   | October                            | November 2022 |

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