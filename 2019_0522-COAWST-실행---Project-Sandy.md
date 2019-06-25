~~~bash
cd ~/COAWST
> mkdir -p run/Projects run/WRF run/ROMS/External 
> cp -rf Projects/Sandy run/Projects
> mv coawstM GENPARM.TBL RRTM_DATA SOILPARM.TBL VEGPARM.TBL LANDUSE.TBL RRTM_DATA_DBL URBPARM.TBL run/WRF
> cp ROMS/External/varinfo.dat run/ROMS/External/

cd run
run> ln -s Projects/Sandy/namelist.input .
run> ln -s Projects/Sandy/wrf* .
run> ln -s WRF/* .

run> mpirun -np 3 coastM Projects/Sandy/coupling_sandy.in > coawst.out
~~~

