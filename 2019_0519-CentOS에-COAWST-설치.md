* PGI 교육용 설치

* HDF5 설치
~~~bash
tar xvfz ../hdf5-1.10.5.tar.gz 
hdf5-1.10.5/
./configure --prefix=/opt/pgisoft/hdf5
make
make install
~~~

* Netcdf-c 설치 
~~~bash
cd /home/cocean/root/netcdf/netcdf-c-4.6.3
export CPPFLAGS="-I/opt/pgisoft/hdf5/include"  
export LDFLAGS="-L/opt/pgisoft/hdf5/lib"
export LIBS="-lhdf5"
./configure --prefix=/opt/pgisoft/netcdf4
make
sudo make install
~~~

* Netcdf-fortran 설치
~~~bash
cd /home/cocean/root/netcdf/netcdf-fortran-4.4.5
export CPPFLAGS="-I/opt/pgisoft/hdf5/include -I/opt/pgisoft/netcdf4/include"
export LDFLAGS="-L/opt/pgisoft/hdf5/lib -L/opt/pgisoft/netcdf4/lib"
export LIBS="-lhdf5 -lnetcdf"
./configure --prefix=/opt/pgisoft/netcdf4
make
sudo make install
~~~

* .bashrc 파일 수정
~~~bash
# User specific aliases and functions
#################################################
#-- binutil
export PATH=/opt/binutils/bin:$PATH
#################################################
#-- pgi
export PGI=/opt/pgi
export LM_LICENSE_FILE=$LM_LICENSE_FILE:$PGI/license.dat
export PATH=$PGI/bin:$PATH
export MANPATH=$MANPATH:$PGI/man
export CC=pgcc
export FC=pgf90
export F90=pgf90
#-- openmpi
export MPI=/opt/pgisoft/openmpi
export PATH=$MPI/bin:$PATH
export MPILIBS=$MPI/lib
export MPIHEADER=-I$MPI/include
#-- hdf5
export HDF5=/opt/pgisoft/hdf5
export PATH=$PATH:$HDF5/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HDF5/lib
#-- netcdf
export NETCDF=/opt/pgisoft/netcdf4
export PATH=$PATH:$NETCDF/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$NETCDF/lib
#################################################
~~~

* ARPACK 설치
~~~bash
vi /home/cocean/COAWST/Lib/ARPACK/ARmake.inc

...
PLAT        = centos
...
PUTILdir     = $(home)/PARPACK/UTIL/MPI
PSRCdir      = $(home)/PARPACK/SRC/MPI
...
ARPACKLIB = $(home)/libarpack_$(PLAT).a
LAPACKLIB = $(home)/liblarpack_$(PLAT).a
PARPACKLIB = $(home)/libparpack_$(PLAT).a
BLASLIB = $(home)/libblas_$(PLAT).a
...
FC      = mpif90
FFLAGS  = -Bstatic -fastsse -Mipa=fast
...

make all
cp lib*.a /opt/pgisoft/arpack
cd /opt/pgisoft/arpack
ln -s libarpack_centos.a libarpack.a
ln -s libparpack_centos.a libparpack.a
~~~

* MCT 설치
~~~bash
cd Lib/MCT
./configure --prefix=/opt/pgisoft/mct
make
make install
~~~

### COAWST 설치
* coawst.bash 수정 & 실행
~~~diff
[cocean@mbp13 COAWST]$ diff ../Git/COAWST/coawst.bash coawst.bash 
50c50
117c117
< export   COAWST_APPLICATION=INLET_TEST
---
> export   COAWST_APPLICATION=SANDY
125c125
< export   MY_ROOT_DIR=/cygdrive/e/data/models/COAWST
---
> export   MY_ROOT_DIR=/home/cocean/COAWST
157c157
< export   NETCDF_CONFIG=/share/apps/netcdf-4.1.3_intel-2011.4.191/bin/nc-config
---
> export   NETCDF_CONFIG=/opt/pgisoft/netcdf4/bin/nc-config
204c204
<  export              FORT=ifort
---
> #export              FORT=ifort
206c206
< #export              FORT=pgi
---
>  export              FORT=pgi
210c210
<  export       USE_NETCDF4=              # compile with NetCDF-4 library
---
>  export       USE_NETCDF4=on            # compile with NetCDF-4 library
213c213
< #export       USE_MY_LIBS=on            # use my library paths below
---
> export       USE_MY_LIBS=on            # use my library paths below
350c350
<       export       ARPACK_LIBDIR=/opt/pgisoft/serial/ARPACK
---
>       export       ARPACK_LIBDIR=/opt/pgisoft/ARPACK
363,366c363,366
<           export        ESMF_DIR=/opt/pgisoft/openmpi/esmf
<           export      MCT_INCDIR=/opt/pgisoft/openmpi/mct/include
<           export      MCT_LIBDIR=/opt/pgisoft/openmpi/mct/lib
<           export  PARPACK_LIBDIR=/opt/pgisoft/openmpi/PARPACK
---
>           export        ESMF_DIR=/opt/pgisoft/esmf
>           export      MCT_INCDIR=/opt/pgisoft/mct/include
>           export      MCT_LIBDIR=/opt/pgisoft/mct/lib
>           export  PARPACK_LIBDIR=/opt/pgisoft/ARPACK
383,384c383,384
<           export       NF_CONFIG=/opt/pgisoft/serial/netcdf4/bin/nf-config
<           export   NETCDF_INCDIR=/opt/pgisoft/serial/netcdf4/include
---
>           export       NF_CONFIG=/opt/pgisoft/netcdf4/bin/nf-config
>           export   NETCDF_INCDIR=/opt/pgisoft/netcdf4/include
449,450c449,450
<    export     MY_HEADER_DIR=${MY_PROJECT_DIR}/Projects/Inlet_test/Coupled
<    export MY_ANALYTICAL_DIR=${MY_PROJECT_DIR}/Projects/Inlet_test/Coupled
---
>    export     MY_HEADER_DIR=${MY_PROJECT_DIR}/Projects/Sandy
>    export MY_ANALYTICAL_DIR=${MY_PROJECT_DIR}/Projects/Sandy
~~~

* COAWST 컴파일 마지막에 링크 에러가 뜰 경우
* [https://www.pgroup.com/userforum/viewtopic.php?t=2438](https://www.pgroup.com/userforum/viewtopic.php?t=2438)
~~~
/opt/binutils/bin/ld: WRF/main/libwrflib.a(module_ra_rrtmg_lwf.o): in function `memory_':
module_ra_rrtmg_lwf.f90:(.text+0x0): multiple definition of `memory_'; ./Build/libUTIL.a(memory.o):memory.f90:(.text+0x0): first defined here
child process exit status 1: /opt/binutils/bin/ld
~~~
* Compiler/Linux-pgi.mk의 FFLAGS에 `-Wl,-z,muldefs` 옵션을 붙여준다. 
~~~diff
[cocean@mbp13 Compilers]$ diff ../../Git/COAWST/Compilers/Linux-pgi.mk Linux-pgi.mk
115c115
<            FFLAGS += -fastsse -Mipa=fast -tp k8-64
---
>            FFLAGS += -fastsse -Mipa=fast -tp k8-64 -Wl,-z,muldefs #kokim
~~~
