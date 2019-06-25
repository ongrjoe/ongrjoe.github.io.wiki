* 새로운 환경 설정
```
conda create -n ferret -c conda-forge pyferret ferret-datasets
conda activate ferret
```

* `~/anaconda3/envs/ferret/etc/activate.d/add_path.sh` 파일 생성, DYDL 패스 추가
```
alias exit="unalias exit;conda deactivate"
#pyferret
export DYLD_FALLBACK_LIBRARY_PATH=/Users/kokim/anaconda3/envs/ferret/lib/
```

* libnetcdf.13.dylib에러 발생시 링크 생성
```
cd anaconda3/envs/lib
ln -s libnetcdf.15.dylib libnetcdf.13.dylib
```

# Minimal survivor kit
[https://github.com/PBrockmann/C-CASCADES_notebooks/blob/master/ferretBasics.ipynb](https://github.com/PBrockmann/C-CASCADES_notebooks/blob/master/ferretBasics.ipynb)
* Commands
```
Open a file: use "/directory1/directory2/myFile.nc"
Close a file: cancel data file
Close all files: cancel data/all
List variables of open datasets: show data or more detailled show data/full
2D plot as rectangular raster: shade var2D
2D plot as contours: contour var2D
1D plot: plot var1D
List a variable: list var
Basic statistic of a variable: stat var
Append command on the same line: cmd ; cmd ; cmd
Set a viewport: set viewport xxx (predefined are left,right,lower,upper,UL,UR,LL,LR)
```
* Common qualifiers
```
/overlay to overlay a plot over a first one (shade, contour, plot)
/graticule=(dash) to draw graticules as dashlines (shade, contour, plot)
/fill to fill up contours (contour)
/lev=(-INF)(low,high,delta)(INF) to specify levels (shade, contour)
/palette=alpha to specify a palette of colors, here alpha.spk (shade, contour)
/hlimits=start:end to limit horizontal scale (shade, contour, plot)
/vlimits=start:end to limit vertical scale (shade, contour, plot)
/vs to plot a variable against another one (plot)
/title=/units= when defining a variable with let
```
* Variables
```
List variables of open datasets: show data
Define a variable: let var = ...
Define a conditionnal variable: let var = if ... then ... else ...
List user defined variables: show var
Cancel all user variables: cancel var/all
```