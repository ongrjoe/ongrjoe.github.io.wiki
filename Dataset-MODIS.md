### 5.DATASET: MODIS
## 좌표변환 - 극지좌표 
- MODIS의 경우 Labmert Azimuthal Equal Area (GCTP) 프로젝션으로 되어 있으며
- 각 조각은 951x951 pixel로 되어 있으며, 05~13 조각을 합성할 경우 8551x8551 pixel로 구성된다.
- 포멧은 hdf로 되어 있으며, h4tonccf 유틸로 netcdf로 변환이 가능하고, ferret을 이용하여 필요한 정보를 추출한다
```csh
#!/bin/csh
set year = 2015
set nday = 244
############# convert to GMT
foreach h (`ls MYD29P1D.A$year$nday.*.hdf`)
# ../h4tonccf $h
 set name = `basename $h .hdf`
 set nh = `echo $name | cut -c20-21`
 set nv = `echo $name | cut -c23-24`
 set region = `echo $nh $nv | awk '{print ($1-1)*950 "/" $1*950 "/" ($2-1)*950 "/" $2*950}'`
 echo $region
cat << EOF > extract.jnl
use "$name.nc"
set memory/size=999
save/file=$name.grd/clobber SEA_ICE_BY_REFLECTANCE
quit
EOF
 ferret -script extract.jnl
 grdedit $name.grd -R$region
end
```

### MODIS 모자이크 합성
```
############ mosaic
set out = MYD29P1D.A$year$nday.grd
foreach nh (`seq -w 05 01 13`)
 foreach nv (`seq -w 05 01 13`)
  set grd = `ls MYD29P1D.A$year$nday.h${nh}v${nv}.*.grd`
  if ($nv == 05) then
   /bin/cp -f $grd temp.grd
  else
   grdpaste $grd temp.grd -Gtemp.grd
  endif
 end
 if ($nh == 05) then
  /bin/cp -f temp.grd $out
 else
  grdpaste $out temp.grd -G$out
 endif
end
```
- 조각을 합성할 경우 상하가 반전되어 있으며, `grdmath $out FLIPLR = $out` 로 상하 또는 좌우를 반전시킨다.
- 좌표를 km단위로 변환시킨다. `grdedit $out -R-4275/4275/-4275/4275`

### GMT의 해안선 overlay
```csh
#!/bin/csh
set region_MODIS = -4275/4275/-4275/4275
set case = MYD29P1D.A2015244
makecpt -T0/255/1 > cpt.cpt
echo 0 255 0 0 23 255 0 0 > cpt.cpt
echo 23 0 255 0 26 0 255 0 >> cpt.cpt
echo 26 0 0 255 255 0 0 255 >> cpt.cpt
grdimage $case.grd -JX15 -B1000::WSne -Ccpt.cpt -P -K > $case.ps
pscoast -R0/360/50:30/90 -JA180/90/15/15 -B90g30/30g10::S -W2,255/0/0 -O >> $case.ps
conv200 $case.ps
```