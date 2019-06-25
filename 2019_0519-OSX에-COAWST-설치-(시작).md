* 참고 페이지 
[https://www.myroms.org/forum/viewtopic.php?f=31&t=3716](https://www.myroms.org/forum/viewtopic.php?f=31&t=3716)
* Install gfortran
~~~
sudo port install gcc9 +gfortran
sudo port install mpi-gcc9 mpi-devel-gcc9

port select --list gcc
sudo port select --set gcc mp-gcc9
sudo port select --set mpi mpich-gcc9-fortran
~~~

* Install macport and components
~~~bash
sudo port install gmake
sudo port install netcdf*
~~~

* Install COAWST/MCT
~~~bash
cd 
./configure
make /Users/kokim/Python/COAWST/Lib/MCT
make install
export MCT_INCDIR=/usr/local/include
export MCT_LIBDIR=/usr/local/lib
~~~