## OSX에 PYROMS 설치 성공
* 관건은 역시 라이브러리....
* 일단 macport를 설치해서 gfortran을 설치한다.
~~~bash
> sudo port install gfortran
~~~

* 아나콘다를 설치하고, 가상환경 설정한다.
~~~bash
> conda create -n py37 -c conda-forge python=3.7 conda numpy scipy matplotlib basemap basemap-data-hires netCDF4 netcdf-fortran lpsolve55 pygridgen
> vi ~/anaconda3/envs/py37/etc/conda/activate.d/path.sh
export LD_LIBRARY_PATH=${CONDA_PREFIX}/lib:${CONDA_PREFIX}/lib/python3.7/site-packages
export PYTHONPATH=${CONDA_PREFIX}/lib/python3.7/site-packages
~~~

* 가상환경 변경을 쉽게 하기 위해 alias를 설정. 나중에 쓰는거지만 gridid.txt파일도 같이 지정
~~~bash
> vi ~/.bash_profile
alias py37="conda activate py37"
export PYROMS_GRIDID_FILE=/Users/kokim/Python/ESMG_pyroms/examples/gridid.txt
> py37
(py37) >
~~~

* 필수 라이브러리 사전 설치
~~~bash
(py37) > git clone http://github.com/matplotlib/natgrid
(py37) > cd natgrid
(py37) > python setup.py build
(py37) > python setup.py install
~~~

* PYROMS은 여러가지가 있는데, ESMG의 PYROMS를 다운로드
~~~bash
(py37) > cd Git
(py37) > git clone https://github.com/ESMG/pyroms
~~~

* PYROMS 설치 (install_pyroms_osx.sh)
~~~bash
export SRC=~/Python/ESMG_pyroms
export PREFIX=$CONDA_PREFIX
export SITE_PACKAGES=${PREFIX}/lib/python3.7/site-packages

# Build and install bathy_smoother
cd $SRC/bathy_smoother
python setup.py build --fcompiler=gnu95
python setup.py install --prefix=${PREFIX}

# Build and install pyroms_toolbox
cd $SRC/pyroms_toolbox
python setup.py build --fcompiler=gnu95
python setup.py install --prefix=${PREFIX}

# Build and install pyroms
cd $SRC/pyroms
python setup.py build --fcompiler=gnu95
python setup.py install --prefix=${PREFIX}
~~~

* Pygridgen 은 conda로 설치 가능하니 Skip
~~~bash
# Build and install nn
cd $SRC/pyroms/external/nn
./configure --prefix=${PREFIX}
make install

# Build and install pyroms_csa
cd $SRC/pyroms/external/csa
./configure --prefix=${PREFIX}
make install

# Build and install gridutils
cd $SRC/pyroms/external/gridutils
./configure CPPFLAGS=-I${PREFIX}/include LDFLAGS=-L${PREFIX}/lib CFLAGS=-I${PREFIX}/include --prefix=${PREFIX}
make install

# Build and install gridgen
cd $SRC/pyroms/external/gridgen
export SHLIBS=-L${PREFIX}/lib
./configure CPPFLAGS=-I${PREFIX}/include LDFLAGS=-L${PREFIX}/lib CFLAGS=-I${PREFIX}/include --prefix=${PREFIX}
make
make lib
make shlib
make install
~~~

* SCRIP 설치
~~~bash
# Build and install scrip. The netCDF configuration is passed explicity via command-line
# variables because nf-config is broken on CentOS 7. The "-j 1" may or may not be needed
# to work around broken dependencies in the make file.
cd $SRC/pyroms/external/scrip/source
make -j 1 PREFIX=${PREFIX} LIBDIR=${PREFIX}/lib INCDIR=${PREFIX}/include LIB="-lnetcdff -lnetcdf -L${PREFIX}/lib" all f2py
make -j 1 PREFIX=${PREFIX} LIBDIR=${PREFIX}/lib INCDIR=${PREFIX}/include LIB="-lnetcdff -lnetcdf -L${PREFIX}/lib" install
~~~

* 다음 파일들은 링크가 필요없을것 같음... 에러나면 실행~
~~~bash
code=cpython-37m-darwin
arch=macosx-10.9-x86_64-3.7

# Copy dynamic libraries to the site-packages directory. They are copied one at a time
# so I can keep track of which ones have been copied.
cd $SRC
cp -v ./pyroms/external/gridutils/libgu.so $SITE_PACKAGES
cp -v ./pyroms/external/gridgen/libgridgen.so $SITE_PACKAGES
cp -v ./pyroms/external/scrip/source/scrip.${code}.so $SITE_PACKAGES
cp -v ./pyroms/build/lib.${arch}/pyroms/_remapping_fast.${code}.so $SITE_PACKAGES
cp -v ./pyroms/build/lib.${arch}/pyroms/_interp.${code}.so $SITE_PACKAGES
cp -v ./pyroms/build/lib.${arch}/pyroms/_obs_interp.${code}.so $SITE_PACKAGES
cp -v ./pyroms/build/lib.${arch}/pyroms/_remapping_fast_weighted.${code}.so $SITE_PACKAGES
cp -v ./pyroms/build/lib.${arch}/pyroms/_remapping.${code}.so $SITE_PACKAGES
cp -v ./pyroms/build/lib.${arch}/pyroms/_iso.${code}.so $SITE_PACKAGES
cp -v ./pyroms_toolbox/build/lib.${arch}/pyroms_toolbox/creep.${code}.so $SITE_PACKAGES
cp -v ./pyroms_toolbox/build/lib.${arch}/pyroms_toolbox/_move_runoff.${code}.so $SITE_PACKAGES
cp -v ./pyroms_toolbox/build/lib.${arch}/pyroms_toolbox/_average.${code}.so $SITE_PACKAGES
cp -v ./pyroms_toolbox/build/lib.${arch}/pyroms_toolbox/_move_river_t.${code}.so $SITE_PACKAGES
~~~

* 다음 명령으로 잘 설치가 되었나 테스트
~~~python
import pyroms
import pygridgen
~~~

* pygridgen library loading에러의 경우 libgu.so 와 libgridgen.so 파일을 pyroms 디렉토리에 복사한다.
~~~bash
cp -v /Users/kokim/anaconda3/envs/py37/lib/libgu.so /Users/kokim/anaconda3/envs/py37/lib/python3.7/site-packages/pyroms/libgu.cpython-37m-darwin.so
cp -v /Users/kokim/anaconda3/envs/py37/lib/libgridgen.so /Users/kokim/anaconda3/envs/py37/lib/python3.7/site-packages/pyroms/libgridgen.cpython-37m-darwin.so
~~~

* pytest에러일 경우 `conda install -c conda-forge pytest`
* PYROMS/example/Yellow_Sea 예제 실행 `python make_YELLOW_grd_v1.py`
* griddata 에러의 경우 scipy.interpolate.griddata로 바꿔준다.
~~~bash
h=griddata((lon.flat, lat.flat), topo.flat, (hgrd.lon_rho, hgrd.lat_rho),method='linear')
#from matplotlib.mlab import griddata
from scipy.interpolate import griddata
...
#h = griddata(lon.flat,lat.flat,topo.flat,hgrd.lon_rho,hgrd.lat_rho)
h=griddata((lon.flat, lat.flat), topo.flat, (hgrd.lon_rho, hgrd.lat_rho),method='linear')
~~~

* 개발은 spyder가 제일 편한듯. spyder를 설치하니 자꾸 에러가 떠서 아니콘다 가상환경을 다시 설치함
~~~bash
> cd ~/anaconda3/envs/py37/bin 
> ls *.app
> rm -rf *.app
> conda update -n some_env --all --yes <br>
~~~