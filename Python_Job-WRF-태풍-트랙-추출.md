1. 2019-06-13 create
***

# WRF-python
* https://wrf-python.readthedocs.io/en/latest/

### 콘다로 설치
```
conda create -n pywrf -c conda-forge conda wrf-python netCDF4 matplotlib basemap basemap-data-hires numpy scipy
```
### 환경 변경
* `conda activate wrf`
* Radio서버(tcsh): `activate pywrf`


# WRF Plot using Matplotlib
### SLP 그리기
```python
from netCDF4 import Dataset
import matplotlib.pyplot as plt
from matplotlib.cm import get_cmap
from mpl_toolkits.basemap import Basemap

from wrf import *

#load data
wrfo = Dataset('wrfout_d01_2017-10-19_00:00:00', 'r')
slp = getvar(wrfo,'slp',72)
lats,lons = latlon_coords(slp)

#basemap object
bm = get_basemap(slp)

#figure
fig = plt.figure(figsize=(12,9))
bm.drawcoastlines(linewidth=0.25)
x,y=bm(to_np(lons),to_np(lats))

bm.contour(x,y,to_np(slp),10,colors="black")
bm.contourf(x,y,to_np(slp),10,cmap=get_cmap("jet"))
plt.colorbar(shrink=0.62)
plt.title("Sea Level Pressure (hPa)")
plt.show()
```

