* https://unidata.github.io/netcdf4-python/netCDF4/index.html
### Change value of variable
```
from netCDF4 import Dataset
import numpy as np

wrfi = Dataset('wrflowinp_d01','a')
wrfi.variables['SST'][:]=28.+273.15
vsst=wrfi.variables['SST']
print(vsst[:])
wrfi.close()
```