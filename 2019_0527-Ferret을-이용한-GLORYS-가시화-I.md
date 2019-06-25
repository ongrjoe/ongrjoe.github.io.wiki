# GLORYS 파일 리스트 작성
## makelist.csh
```csh
#!/bin/csh

/bin/rm -f glorys.list
foreach f (`ls -r /md1203/DATASET/CMEMS/001-030-GLORYS12V1/????/NWP*.nc`)
set date0 = `basename $f .nc | replace "_" " " | awk '{print $2}'`

echo $date0 $f >> glorys.list
end
```
## glorys.list
```
2017-10-31 /md1203/DATASET/CMEMS/001-030-GLORYS12V1/2017/NWP_2017-10-31.nc
2017-10-30 /md1203/DATASET/CMEMS/001-030-GLORYS12V1/2017/NWP_2017-10-30.nc
2017-10-29 /md1203/DATASET/CMEMS/001-030-GLORYS12V1/2017/NWP_2017-10-29.nc
2017-10-28 /md1203/DATASET/CMEMS/001-030-GLORYS12V1/2017/NWP_2017-10-28.nc
2017-10-27 /md1203/DATASET/CMEMS/001-030-GLORYS12V1/2017/NWP_2017-10-27.nc
2017-10-26 /md1203/DATASET/CMEMS/001-030-GLORYS12V1/2017/NWP_2017-10-26.nc
2017-10-25 /md1203/DATASET/CMEMS/001-030-GLORYS12V1/2017/NWP_2017-10-25.nc
...
```

# Plot 스크립트
## 2plot-w-2017.csh
```csh
#!/bin/csh
set dates = `cat glorys.list.2017 | awk '{print $1}'`
set files = `cat glorys.list.2017 | awk '{print $2}'`

foreach n (`seq 1 1 $#dates`)
############################
set d = $dates[$n]
set f = $files[$n]
set nc = GLORYS-$d.nc
set jnl = plot-glorys.jnl
echo $nc

mkdir -p $d ; cd $d

ln -fs $f $nc
ln -fs ../script/*.spk ../script/_*.jnl .

echo use $nc > $jnl
echo define symbol DATENOW = $d >> $jnl
echo define symbol DATASET = 1 >> $jnl
cat ../script/plot9_w.jnl >> $jnl

plot-jnl.csh $jnl glorys-w-$d

cd ..
############################
end
```

# Ferret plot script
## plot9_w.jnl
```ferret
**************************************
*use GLORYS.nc
*define symbol DATENOW = 2017-10-31
*define symbol DATASET = 1            !1=GLORYS 2=SODA
**************************************
```
### 미리 정의된 스크립트 로딩
```
go _view.jnl
go "/md1202/UTIL/FERRET_scripts/bin/color.jnl"
go _isabu.jnl
```
### 영역 지정
```
************************************** set region
define symbol x0 = 125
define symbol x1 = 135
define symbol y0 = 13
define symbol y1 = 23
define symbol dx = 0.1
define symbol z0 = 0
define symbol z1 = 150
define symbol dz = 5
```
### 변수명 확인
```
************************************** set variable
IF `($DATASET) EQ 1` THEN              !GLORYS
 let h_0 = ZOS
 let t_0 = THETAO
 let s_0 = SO
 let u_0 = UO
 let v_0 = VO
 let w_0 = WT !soda
ELIF `($DATASET) EQ 2` THEN            !SODA
 let h_0 = SSH !soda
 let t_0 = TEMP
 let s_0 = SALT
3let u_0 = U
 let v_0 = V
 let w_0 = WT
ENDIF
```
### 밀도, divergence, vorticity 계산
```
************************************** calc density and dw/dz,w
let density = RHO_UN(s_0,t_0,z[gz=t_0])-1000 !kg/m3
let sigma_t = density - 1000
let mld_sig = sigma_t[k=1]+0.2
let zero_at_mld_sig = sigma_t - mld_sig
let mld_z = zero_at_mld_sig[z=@loc:0]
let div = (-1)*(u_0[x=@ddc]+v_0[y=@ddc])   !divergence
let dv_0 = div
let dv7_0 = div[x=@SPZ:7,y=@SPZ:7]
let we_0 = dv_0[z=@iin]                    !Eulerian Vertical Velocity
let we7_0 = dv7_0[z=@iin]                    !Eulerian Vertical Velocity
let rvort_0 = (v_0[x=@ddc]-u_0[y=@ddc])    !Z-component of relative vorticity
```
### 격자 interpolation
```
************************************** regrid, expand
define axis/x=($x0):($x1):($dx)       xlong
define axis/y=($y0):($y1):($dx)       ylat
define axis/z=($z0):($z1):($dz)/depth zdepth
define grid/x=xlong/y=ylat grid2d
define grid/x=xlong/y=ylat/z=zdepth grid3d
*
let h_1 = h_0[g=grid2d]
let t_1 = t_0[g=grid3d]
let s_1 = s_0[g=grid3d]
let u_1 = u_0[g=grid3d]
let v_1 = v_0[g=grid3d]
let w_1 = w_0[g=grid3d]
let de_1 = density[g=grid3d]
let we_1 = we_0[g=grid3d]
let dv_1 = dv_0[g=grid3d]
let rv_1 = rvort_0[g=grid3d]
let ml_1 = mld_z[g=grid2d]
*
let t_2 = t_1[k=@FNR]
let s_2 = s_1[k=@FNR]
let u_2 = u_1[k=@FNR]
let v_2 = v_1[k=@FNR]
let w_2 = w_1[k=@FNR]
let de_2 = de_1[k=@FNR]
let we_2 = we_1[k=@FNR]
let dv_2 = dv_1[k=@FNR]
let rv_2 = rv_1[k=@FNR]
```
### Unit 변경
```
************************************** change unit
let h_cm  = h_1*100
let t_cel = t_2
let s_psu = s_2
let u_cms = u_2*100
let v_cms = v_2*100
let m_cms = (u_2*u_2+v_2*v_2)^0.5*100
let w_e6  = w_2*1000000
let de_kgm = de_2
let we_e6 = we_2*1000000
let dv_e6 = dv_2*1000000
let rv_e6 = rv_2*1000000
*
```
### Mixed Layer Depth 적용 
```
let ml_m = ml_1
let mask = IF z LE t_cel*0+ml_m THEN 1
let we_mld = we_e6*mask
**************************************
```
### 에디 중심 검색
```
************************************** find max ssh location
let ssh_win = h_1[x=126.5:134.5,y=17:20.5]
let zero_at_max = ssh_win[x=@MAX,y=@MAX]-ssh_win
let zmaxlons = zero_at_max[x=@loc:0.0]
let zmaxlats = zero_at_max[y=@loc:0.0]
let zmaxlon = zmaxlons[y=@AVE]
let zmaxlat = zmaxlats[x=@AVE]
**************************************
**************************************
**************************************
```
### 그림작성
```
**************************************
set view t2x2_11
ppl axlabp,-1,-1
go _plotxy_wmld_rv.jnl
go _sectionx.jnl `zmaxlon`
go _sectiony.jnl `zmaxlat`
**************************************
**************************************
**************************************
set view t2x8_28
ppl axlabp,0,-1
go _plotx_h.jnl `zmaxlat`
go _sectionx.jnl `zmaxlon`
**************************************
set view t2x8_27
ppl axlabp,0,-1
go _plotxz_t.jnl `zmaxlat`
go _sectionx.jnl `zmaxlon`
**************************************
set view t2x8_26
ppl axlabp,0,-1
go _plotxz_s.jnl `zmaxlat`
go _sectionx.jnl `zmaxlon`
**************************************
set view t2x8_25
ppl axlabp,0,-1
go _plotxz_d.jnl `zmaxlat`
go _sectionx.jnl `zmaxlon`
**************************************
*set view t2x8_24
*ppl axlabp,0,-1
*go _plotxz_u.jnl `zmaxlat`
*go _sectionx.jnl `zmaxlon`
**************************************
*set view t2x8_24
*ppl axlabp,0,-1
*go _plotxz_v.jnl `zmaxlat`
*go _sectionx.jnl `zmaxlon`
**************************************
set view t2x8_24
ppl axlabp,0,-1
go _plotxz_m_v.jnl `zmaxlat`
go _sectionx.jnl `zmaxlon`
**************************************
set view t2x8_23
ppl axlabp,0,-1
go _plotxz_dv_mld.jnl `zmaxlat`
go _sectionx.jnl `zmaxlon`
**************************************
set view t2x8_22
ppl axlabp,0,-1
go _plotxz_rv.jnl `zmaxlat`
go _sectionx.jnl `zmaxlon`
**************************************
```

## Sub 스크립트
### _isabu.jnl
```
* area
let x2017box = {127.5,133.5,133.5,127.5,127.5}
let y2017box = {20.50,20.50,17.50,17.50,20.50}
let x2018box = {126.5,134.0,134.0,126.5,126.5}
let y2018box = {21.50,21.50,18.00,18.00,21.50}
* track
let x2017track = {133.5,127.5,127.5,133.5,133.5,132.5,132.5,131.5,131.5,127.5,12
7.5,130.5}
let y2017track = {20.50,20.50,19.50,19.50,17.50,17.50,18.50,18.50,17.50,17.50,18
.50,18.50}
* section
let x2017sec1 = {133.5,127.5}
let y2017sec1 = {20.50,20.50}
let x2017sec2 = {133.5,127.5}
let y2017sec2 = {19.50,19.50}
let x2017sec3 = {133.5,127.5}
let y2017sec3 = {18.50,18.50}
let x2017sec4 = {133.5,127.5}
let y2017sec4 = {17.50,17.50}
```
### _plotx_h.jnl
```
**************************************
define symbol vlimit1 = 50:150:10
**************************************
ppl shaset reset
ppl DFLTFNT DR
set region/x=($x0):($x1)/y=$1/z=($z0):($z1)
**************************************
go _rgb.jnl 0 0 0
plot/nolab/vlimits=($vlimit1) h_cm
*
label/nouser `($ppl$xlen)-0.05`,`0.05`,1,0,0.13,"($DATENOW)"
label/nouser `($ppl$xlen)-0.05`,`($ppl$ylen)-0.2`,1,0,0.13,"Lat.=$1"
label/nouser 0.05,0.05, -1,0,0.13,"SSH above Geoid (cm)"
```
### _plotx_we.jnl
```
**************************************ss
define symbol vlimit1 = -20:20:5
**************************************
ppl shaset reset
ppl DFLTFNT DR
set region/x=($x0):($x1)/y=$1/z=($z0):($z1)
**************************************
go _rgb.jnl 0 0 0
plot/nolab/vlimits=($vlimit1) we_e6[z=0:($2)@AVE]
plot/nolab/vs/ov/line/thick=1 {-9999,9999},{0,0}
*
go _rgb.jnl 0 0 0
label/nouser `($ppl$xlen)-0.05`,`0.05`,1,0,0.13,"($DATENOW)"
label/nouser `($ppl$xlen)-0.05`,`($ppl$ylen)-0.2`,1,0,0.13,"Lat.=($1) (0-($2)m)"
label/nouser 0.05,0.05, -1,0,0.13,"W_e (x10^-^6 m/s)"
```
### _plotx_we_rv.jnl
```
**************************************ss
define symbol vlimit1 = -10:10:1
**************************************
ppl shaset reset
ppl DFLTFNT DR
set region/x=($x0):($x1)/y=$1/z=($z0):($z1)
**************************************
go _rgb.jnl 0 0 0
plot/nolab/vlimits=($vlimit1) we_e6[z=0:150@AVE]
plot/nolab/vs/ov {-9999,9999},{0,0}
go _rgb.jnl 99 0 0
plot/nolab/ov rv_e6[z=0:50@AVE]
label/nouser `($ppl$xlen)-0.05`,`($ppl$ylen)-0.25`, 1,0,0.13,"Rel. Vorticity (x1
0^-^5 s^-^1)"
*
go _rgb.jnl 0 0 0
label/nouser `($ppl$xlen)-0.05`,`0.05`,1,0,0.13,"($DATENOW)"
label/nouser 0.05,0.05,               -1,0,0.13,"Lat.=$1 (0-150m)"
label/nouser 0.05,`($ppl$ylen)-0.25`, -1,0,0.13,"W_e (x10^-^5 m/s)"

```
### _plotx_wmld.jnl
```
**************************************ss
define symbol vlimit1 = -30:30:5
**************************************
ppl shaset reset
ppl DFLTFNT DR
set region/x=($x0):($x1)/y=$1/z=($z0):($z1)
**************************************
go _rgb.jnl 0 0 0
plot/nolab/vlimits=($vlimit1) we_mld[z=@AVE]
plot/nolab/vs/ov/line/thick=1 {-9999,9999},{0,0}
*
go _rgb.jnl 0 0 0
label/nouser `($ppl$xlen)-0.05`,`0.05`,1,0,0.13,"($DATENOW)"
label/nouser 0.05,0.05,               -1,0,0.13,"Lat.=($1) (Upper MLD)"
label/nouser 0.05,`($ppl$ylen)-0.25`, -1,0,0.13,"W_e (x10^-^6 m/s)"
```
### _plotxy_s_h.jnl
```
**************************************
define symbol pal1   = split_bg_yr.spk
define symbol range1 = (-inf)(33.5,35.5,0.05)(inf)
define symbol range2 = (0,200,5)DARK(0,200,20)DASH(0,95,5)
define symbol vlength  = 100
define symbol vskip    = 3
**************************************
ppl shaset reset
ppl DFLTFNT DR
set region/x=($x0):($x1)/y=($y0):($y1)
**************************************
fill/z=0/nolab/palette=($pal1)/levels=($range1) s_psu
*
go _rgb.jnl 0 0 0
vector/z=0/nolab/overlay/length=($vlength)/xskip=($vskip)/yskip=($vskip) u_cms,v
_cms
ppl veckey,`($XAXIS_MAX)-2.5`,`($YAXIS_MAX)+0.4`,,(f6.1," cm/s")
ppl vector/overlay
*
poly/line/nolab/ov/fill/pal=white {125,125,135,135},{13,13.6,13.6,13},0
*
go _rgb.jnl 99 99 99
contour/z=0/nolab/ov/levels=($range2) h_cm
*
go _rgb.jnl 0 0 0
label/nouser `($ppl$xlen)-0.05`,`0.07`,1,0,0.12,"($DATENOW)"
label/nouser 0.1,0.07,-1,0,0.12,"SSS (psu) & SSH (cm)"
```
### _plotxy_we_rv.jnl
```
**************************************
define symbol pal1   = blue_red_centered
define symbol range1 = (-inf)(-20,20,1)(inf)
define symbol range2 = (-20,20,2)
**************************************
ppl shaset reset
ppl DFLTFNT DR
set region/x=($x0):($x1)/y=($y0):($y1)/z=0
**************************************
fill/nolab/palette=($pal1)/levels=($range1) we_e6[z=0:50@AVE]
*
go _rgb.jnl 0 0 0
contour/nolab/ov/levels=($range2) rv_e6
label/nouser 0.05,`($ppl$ylen)-0.5`,-1,0,0.15,"Rel. Vorticity (x10^-^6 s^-^1)"
*
go _rgb.jnl 0 0 0
label/nouser `($ppl$xlen)-0.05`,`0.05`,1,0,0.15,"($DATENOW)"
label/nouser 0.05,`($ppl$ylen)-0.25`,-1,0,0.15,"W_e^0^-^5^0^m (x10^-^6 m/s)"
```
### _plotxy_wmld_rv.jnl
```
**************************************
define symbol pal1   = blue_red_centered
define symbol range1 = (-inf)(-40,40,2)(inf)
define symbol range2 = (-50,50,5)
**************************************
ppl shaset reset
ppl DFLTFNT DR
set region/x=($x0):($x1)/y=($y0):($y1)
**************************************
fill/nolab/palette=($pal1)/levels=($range1) we_mld[z=@AVE]
*
go _rgb.jnl 0 0 0
contour/z=0/nolab/ov/levels=($range2) rv_e6
*
poly/line/nolab/ov/fill/pal=white {125,125,135,135},{13,14.1,14.1,13},0
*
go _rgb.jnl 0 0 0
label/nouser `($ppl$xlen)-0.05`,`0.07`,1,0,0.12,"($DATENOW)"
label/nouser 0.1,0.29,-1,0,0.12,"Rel. Vorticity (x10^-^6 s^-^1)"
label/nouser 0.1,0.07,-1,0,0.12,"W_e^0^-^M^L^D (x10^-^6 m/s)"
```
### _plotxz_d.jnl
```
**************************************
define symbol pal1 = blue_red_centered
define symbol range1 = (-inf)(20,22,0.1)(inf)
define symbol range2 = (10,21.4,0.1)
**************************************
ppl shaset reset
ppl DFLTFNT DR
set region/x=($x0):($x1)/y=$1/z=($z0):($z1)
**************************************
go _rgb.jnl 0 0 0
fill/nolab/palette=($pal1)/levels=($range1) de_kgm
contour/nolab/ov/levels=($range2) de_kgm
*
go _rgb.jnl 99 99 99
label/nouser `($ppl$xlen)-0.05`,`0.05`,1,0,0.13,"($DATENOW)"
label/nouser `($ppl$xlen)-0.05`,`($ppl$ylen)-0.2`,1,0,0.13,"Lat.=$1"
label/nouser 0.05,0.05, -1,0,0.13,"Density (kg/m^3)"
::::::::::::::
_plotxz_dv.jnl
::::::::::::::
**************************************
define symbol pal1 = blue_red_centered
define symbol range1 = (-inf)(-2,2,0.2)(inf)
**************************************
ppl shaset reset
ppl DFLTFNT DR
set region/x=($x0):($x1)/y=$1/z=($z0):($z1)
**************************************
go _rgb.jnl 0 0 0
fill/nolab/palette=($pal1)/levels=($range1) dv_e6
contour/nolab/ov/levels=($range1) dv_e6
go _rgb.jnl 99 0 0
*plot/nolab/ov ml_m
*
go _rgb.jnl 0 0 0
label/nouser `($ppl$xlen)-0.05`,`0.05`,1,0,0.13,"($DATENOW)"
label/nouser `($ppl$xlen)-0.05`,`($ppl$ylen)-0.2`,1,0,0.13,"Lat.=$1"
label/nouser 0.05,0.05, -1,0,0.13,"Divergency (x10^-^6 s^-^1)"
```

### _plotxz_m.jnl
```
**************************************
define symbol pal1 = light_bottom
define symbol range1 = (0,100,5)(inf)
**************************************
ppl shaset reset
ppl DFLTFNT DR
set region/x=($x0):($x1)/y=$1/z=($z0):($z1)
**************************************
go _rgb.jnl 0 0 0
fill/nolab/palette=($pal1)/levels=($range1) m_cms
contour/nolab/ov m_cms
*contour/nolab/ov/levels=($range1) m_cms
*
label/nouser `($ppl$xlen)-0.05`,`0.05`,1,0,0.13,"($DATENOW)"
label/nouser `($ppl$xlen)-0.05`,`($ppl$ylen)-0.2`,1,0,0.13,"Lat.=$1"
label/nouser 0.05,0.05, -1,0,0.13,"Velocity (cm/s)"
```
### _plotxz_t.jnl
```
**************************************
define symbol pal1 = blue_red_centered
define symbol range1 = (-inf)(26,31,0.2)(inf)
**************************************
ppl shaset reset
ppl DFLTFNT DR
set region/x=($x0):($x1)/y=$1/z=($z0):($z1)
**************************************
go _rgb.jnl 0 0 0
fill/nolab/palette=($pal1)/levels=($range1) t_cel
contour/nolab/ov t_cel
*contour/nolab/ov/levels=($range1) t_cel
*
go _rgb.jnl 99 99 99
label/nouser `($ppl$xlen)-0.05`,`0.05`,1,0,0.13,"($DATENOW)"
label/nouser `($ppl$xlen)-0.05`,`($ppl$ylen)-0.2`,1,0,0.13,"Lat.=$1"
label/nouser 0.05,0.05, -1,0,0.13,"Potential Temperature (deg C)"
```
### _rgb.jnl
```
ppl color,1,$1,$2,$3
ppl color,2,$1,$2,$3
ppl color,3,$1,$2,$3
ppl color,4,$1,$2,$3
ppl color,5,$1,$2,$3
ppl color,6,$1,$2,$3
ppl color,7,$1,$2,$3
```
### _sectionx.jnl
```
go _rgb 0 99 0
plot/over/vs/nolab/dash/thick=3 {$1,$1},{-9999,9999}
```
### _sectiony.jnl
```
go _rgb 0 99 0
plot/over/vs/nolab/dash/thick=3 {-9999,9999},{$1,$1}
```
### split_bg_yr.spk
```
    0.0    0.0    0.0   50.0
    5.0    0.0    0.0  100.0
   30.0    0.0  100.0  100.0
   35.0    0.0   80.0   40.0
   40.0    0.0  100.0    0.0
   40.1  100.0  100.0    0.0
   60.0  100.0   50.0    0.0
   80.0  100.0    0.0    0.0
  100.0   50.0    0.0    0.0
```
### _view.jnl
```
*1x1
define view/xlimits=0.15,0.85/ylimits=0.150,0.875/axes v1x1_11
*2x1
define view/xlimits=0.15,0.44/ylimits=0.150,0.875/axes v2x1_11
define view/xlimits=0.56,0.85/ylimits=0.150,0.875/axes v2x1_21
*2x2
define view/xlimits=0.15,0.44/ylimits=0.150,0.495/axes v2x2_11
define view/xlimits=0.15,0.44/ylimits=0.530,0.875/axes v2x2_12
define view/xlimits=0.56,0.85/ylimits=0.150,0.495/axes v2x2_21
define view/xlimits=0.56,0.85/ylimits=0.530,0.875/axes v2x2_22
*2x4
define view/xlimits=0.15,0.44/ylimits=0.150,0.305/axes v2x4_11
define view/xlimits=0.15,0.44/ylimits=0.340,0.495/axes v2x4_12
define view/xlimits=0.15,0.44/ylimits=0.530,0.685/axes v2x4_13
define view/xlimits=0.15,0.44/ylimits=0.720,0.875/axes v2x4_14
define view/xlimits=0.56,0.85/ylimits=0.150,0.305/axes v2x4_21
define view/xlimits=0.56,0.85/ylimits=0.340,0.495/axes v2x4_22
define view/xlimits=0.56,0.85/ylimits=0.530,0.685/axes v2x4_23
define view/xlimits=0.56,0.85/ylimits=0.720,0.875/axes v2x4_24
*2x8
define view/xlimits=0.15,0.44/ylimits=0.150,0.210/axes v2x8_11
define view/xlimits=0.15,0.44/ylimits=0.245,0.305/axes v2x8_12
define view/xlimits=0.15,0.44/ylimits=0.340,0.400/axes v2x8_13
define view/xlimits=0.15,0.44/ylimits=0.435,0.495/axes v2x8_14
define view/xlimits=0.15,0.44/ylimits=0.530,0.590/axes v2x8_15
define view/xlimits=0.15,0.44/ylimits=0.625,0.685/axes v2x8_16
define view/xlimits=0.15,0.44/ylimits=0.720,0.780/axes v2x8_17
define view/xlimits=0.15,0.44/ylimits=0.815,0.875/axes v2x8_18
define view/xlimits=0.56,0.85/ylimits=0.150,0.210/axes v2x8_21
define view/xlimits=0.56,0.85/ylimits=0.245,0.305/axes v2x8_22
define view/xlimits=0.56,0.85/ylimits=0.340,0.400/axes v2x8_23
define view/xlimits=0.56,0.85/ylimits=0.435,0.495/axes v2x8_24
define view/xlimits=0.56,0.85/ylimits=0.530,0.590/axes v2x8_25
define view/xlimits=0.56,0.85/ylimits=0.625,0.685/axes v2x8_26
define view/xlimits=0.56,0.85/ylimits=0.720,0.780/axes v2x8_27
define view/xlimits=0.56,0.85/ylimits=0.815,0.875/axes v2x8_28
**************************************************************
*2x2
define view/xlimits=0.15,0.44/ylimits=0.150,0.520/axes t2x2_11
define view/xlimits=0.15,0.44/ylimits=0.530,0.900/axes t2x2_12
define view/xlimits=0.56,0.85/ylimits=0.150,0.520/axes t2x2_21
define view/xlimits=0.56,0.85/ylimits=0.530,0.900/axes t2x2_22
*2x4
define view/xlimits=0.15,0.44/ylimits=0.150,0.330/axes t2x4_11
define view/xlimits=0.15,0.44/ylimits=0.340,0.520/axes t2x4_12
define view/xlimits=0.15,0.44/ylimits=0.530,0.710/axes t2x4_13
define view/xlimits=0.15,0.44/ylimits=0.720,0.900/axes t2x4_14
define view/xlimits=0.56,0.85/ylimits=0.150,0.330/axes t2x4_21
define view/xlimits=0.56,0.85/ylimits=0.340,0.520/axes t2x4_22
define view/xlimits=0.56,0.85/ylimits=0.530,0.710/axes t2x4_23
define view/xlimits=0.56,0.85/ylimits=0.720,0.900/axes t2x4_24
*2x8
define view/xlimits=0.15,0.44/ylimits=0.150,0.235/axes t2x8_11
define view/xlimits=0.15,0.44/ylimits=0.245,0.330/axes t2x8_12
define view/xlimits=0.15,0.44/ylimits=0.340,0.425/axes t2x8_13
define view/xlimits=0.15,0.44/ylimits=0.435,0.520/axes t2x8_14
define view/xlimits=0.15,0.44/ylimits=0.530,0.615/axes t2x8_15
define view/xlimits=0.15,0.44/ylimits=0.625,0.710/axes t2x8_16
define view/xlimits=0.15,0.44/ylimits=0.720,0.805/axes t2x8_17
define view/xlimits=0.15,0.44/ylimits=0.815,0.900/axes t2x8_18
define view/xlimits=0.56,0.85/ylimits=0.150,0.235/axes t2x8_21
define view/xlimits=0.56,0.85/ylimits=0.245,0.330/axes t2x8_22
define view/xlimits=0.56,0.85/ylimits=0.340,0.425/axes t2x8_23
define view/xlimits=0.56,0.85/ylimits=0.435,0.520/axes t2x8_24
define view/xlimits=0.56,0.85/ylimits=0.530,0.615/axes t2x8_25
define view/xlimits=0.56,0.85/ylimits=0.625,0.710/axes t2x8_26
define view/xlimits=0.56,0.85/ylimits=0.720,0.805/axes t2x8_27
define view/xlimits=0.56,0.85/ylimits=0.815,0.900/axes t2x8_28
```


# jnl 실행 및 png 파일 생성 스크립트
### plot-jnl.csh
```csh
#!/bin/csh
set jnl  = $1
set name = $2

/bin/rm -f $name.plt $name.plt.*
ferret -nojnl -batch $name.plt -script $jnl #ferret 실행
Fprint -p portrait -l cps -R -o $name.ps $name*.plt #ferret 출력물을 PS 파일로 변환
ps_thicken $name.ps 2 > $name.eps #PS파일의 줄 두께를 두껍게
ps2pdf $name.eps $name.pdf #pdf로 변환 (side 마진 때문에)
convert -trim -density 300 $name.pdf $name.png #png로 변환 300 DPI
convert -geometry 720 $name.png $name.jpg #jpg로 변환 (파일크기 작게)
``` 
