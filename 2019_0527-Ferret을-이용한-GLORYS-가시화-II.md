# 파일변환
### 1calc-vert.csh
```csh
#!/bin/csh
set dates = `cat glorys.list.2017 | awk '{print $1}'`
set files = `cat glorys.list.2017 | awk '{print $2}'`

/bin/rm -f glorys-warmeddy.nc
foreach n (`seq 1 1 $#dates`)
############################
set d = $dates[$n]
set f = $files[$n]
set nc = GLORYS-$d.nc
set jnl = plot-glorys.jnl
echo $nc

mkdir -p $d ; cd $d

ln -fs $f $nc

echo use $nc > $jnl
echo define symbol DATENOW = $d >> $jnl
echo define symbol DATASET = 1 >> $jnl
cat ../script/section.jnl >> $jnl

ferret -script $jnl

cd ..
############################
end
```
### section.jnl
```jnl
**************************************
*use GLORYS.nc
*define symbol DATENOW = 2017-10-31
*define symbol DATASET = 1            !1=GLORYS 2=SODA
**************************************
*go _view.jnl
*go "/md1202/UTIL/FERRET_scripts/bin/color.jnl"
*go _isabu.jnl
************************************** set region
define symbol x0 = 125
define symbol x1 = 135
define symbol y0 = 13
define symbol y1 = 23
define symbol dx = 0.1
define symbol z0 = 0
define symbol z1 = 150
define symbol dz = 5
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
************************************** calc density and dw/dz,w
let density = RHO_UN(s_0,t_0,z[gz=t_0])-1000 !kg/m3
let sigma_t = density - 1000
let mld_sig = sigma_t[k=1]+0.2
let zero_at_mld_sig = sigma_t - mld_sig
let mld_z = zero_at_mld_sig[z=@loc:0]
let div = (-1)*(u_0[x=@ddc]+v_0[y=@ddc])   !divergency
let dv_0 = div
let dv7_0 = div[x=@SPZ:7,y=@SPZ:7]
let we_0 = dv_0[z=@iin]                    !Eulerian Vertical Velocity
let we7_0 = dv7_0[z=@iin]                    !Eulerian Vertical Velocity
let rvort_0 = (v_0[x=@ddc]-u_0[y=@ddc])    !Z-component of relative vorticity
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
let we7_1 = we7_0[g=grid3d]
let dv_1 = dv_0[g=grid3d]
let rv_1 = rvort_0[g=grid3d]
let ml_1 = mld_z[g=grid2d]
*
*
let t_2 = t_1[k=@FNR]
let s_2 = s_1[k=@FNR]
let u_2 = u_1[k=@FNR]
let v_2 = v_1[k=@FNR]
let w_2 = w_1[k=@FNR]
let de_2 = de_1[k=@FNR]
let we_2 = we_1[k=@FNR]
let we7_2 = we7_1[k=@FNR]
let dv_2 = dv_1[k=@FNR]
let rv_2 = rv_1[k=@FNR]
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
let we7_e6 = we7_2*1000000
let dv_e6 = dv_2*1000000
let rv_e6 = rv_2*1000000
*
let ml_m = ml_1
let mask = IF z LE t_cel*0+ml_m THEN 1
let we_mld = we_e6*mask
let we7_mld = we7_e6*mask
**************************************
************************************** find max ssh location
let ssh_win = h_1[x=126.5:134.5,y=17:20.5]
let zero_at_max = ssh_win[x=@MAX,y=@MAX]-ssh_win
let zmaxlons = zero_at_max[x=@loc:0.0]
let zmaxlats = zero_at_max[y=@loc:0.0]
let zmaxlon = zmaxlons[y=@AVE]
let zmaxlat = zmaxlats[x=@AVE]
**************************************
**************************************
let ysec = h_cm*0+`zmaxlat`
**************************************
**************************************
save/file=WARMEDDY-($DATENOW).nc/y=`zmaxlat`/clobber h_cm[y=@AVE],t_cel[y=@AVE],s_psu[y=@AVE],u_cms[y=@AVE],v_cms[y=@AVE],m_cms[y=@AVE],de_kgm[y=@AVE],we_e6[y=@AVE],dv_e6[y=@AVE],rv_e6[y=@AVE],mask[y=@AVE],ysec[y=@AVE],ml_m[y=@AVE],we7_e6[y=@AVE]
```

# 변환파일 merging
### makedes_GLORY.csh
```csh
#!/bin/csh

set des   = GLORY.des
set files = `ls --color=never 2017-*/WARMEDDY-*.nc`

#####################################
cat << EOF > $des
&FORMAT_RECORD
   D_TYPE             = '  MC'
   D_FORMAT           = '  1A'
/

&BACKGROUND_RECORD
   D_TITLE            = ''
   D_T0TIME           = '01-JAN-1900 12:00:00'
   D_TIME_UNIT        = 86400
   D_TIME_MODULO      = .FALSE.
   D_CALTYPE          = 'GREGORIAN'
/
!  D_CALTYPE          = '360_DAY'

&MESSAGE_RECORD
   D_MESSAGE          = ' '
   D_ALERT_ON_OPEN    = .FALSE.
   D_ALERT_ON_OUTPUT  = .FALSE.
/

&EXTRA_RECORD
/
EOF



foreach f ($files)
set yy = `basename $f .nc | replace "\-" " " | awk '{print int($2)}'`
set mm = `basename $f .nc | replace "\-" " " | awk '{print int($3)}'`
set dd = `basename $f .nc | replace "\-" " " | awk '{print int($4)}'`
set delta = `python -c "from datetime import date as D;print((D($yy,$mm,$dd)-D(1900,1,1)).days)"`
echo $yy $mm $dd $delta

if ($delta) then
cat << EOF >> $des
&STEPFILE_RECORD
   S_FILENAME         = '$f'
   S_AUX_SET_NUM      = 0
   S_START            = $delta
   S_END              = $delta
   S_DELTA            = 1
   S_NUM_OF_FILES     = 1
   S_REGVARFLAG       = ' '
/
EOF
else
 echo bad $f
endif

end

cat << EOF >> $des
&STEPFILE_RECORD
   S_FILENAME         = '**END OF STEPFILES**'
/
EOF                                                                        
```
# Plot
### plot-sec.jnl
```
use GLORY.des
go "/md1202/UTIL/FERRET_scripts/bin/color.jnl"
go "script/_view.jnl"
*****************************
set region/t="15-Jul-2017":"15-Oct-2017"
*****************************
set view t2x4_14
ppl axlabp,0,-1
go "script/_plotxt_mld.jnl"
*
label/nouser 0,`($ppl$ylen)+0.3`,-1,0,0.13,"GLORYS12V1"
*****************************
set view t2x4_13
ppl axlabp,0,-1
go "script/_plotxt_tmld.jnl"
*****************************
set view t2x4_12
ppl axlabp,0,-1
go "script/_plotxt_smld.jnl"
*****************************
set view t2x4_11
ppl axlabp,-1,-1
go "script/_plotxt_dmld.jnl"
*****************************
set view t2x4_24
ppl axlabp,0,-1
go "script/_plotxt_h.jnl"
*****************************
set view t2x4_23
ppl axlabp,0,-1
go "script/_plotxt_w7.jnl"
*****************************
set view t2x4_22
ppl axlabp,-1,-1
go "script/_plotxt_ohc.jnl"
```

# MLD 내 density 수직적분치 계산
### _plotxt_dmld.jnl
```
**************************************
define symbol pal1 = blue_red_centered
define symbol range1 = (-inf)(20,22,0.1)(inf)
define symbol range2 = (10,21.4,0.1)
**************************************
ppl shaset reset
ppl DFLTFNT DR
**************************************
let d_mld = de_kgm*mask
go "script/_rgb.jnl" 0 0 0
fill/nolab/palette=($pal1)/levels=($range1) d_mld[z=@AVE]
label/nouser 0.05,0.05, -1,0,0.13,"Density^0^-^M^L^D (kg/m^3)"
```
# OHC 계산
### _plotxt_ohc.jnl
```
**************************************
define symbol pal1 = blue_red_centered
define symbol range1 = (-inf)(50,200,10)(inf)
**************************************
ppl shaset reset
ppl DFLTFNT DR
**************************************
let pres=z[g=t_cel]
let rho=rho_un(s_psu,t_cel,pres)
go "script/compute_spec_heat.jnl" s_psu t_cel pres cp
let delta=t_cel-26 ! 26 degC
let layer=delta[z=@loc:0]
let heat=rho*cp*(t_cel-26)/100/100/1000
let heatmask = if (pres le layer) then heat
go "script/_rgb.jnl" 0 0 0
fill/nolab/palette=($pal1)/levels=($range1) heatmask[z=@din]
*fill/nolab heatmask[z=@din]
label/nouser 0.05,0.05, -1,0,0.13,"Ocean heat Contents (kJ/cm^2)"
```
### compute_spec_heat.jnl
```
! Computes the specific heat capacity of seawater in units of J/(kg deg.C) given the salinity, temperature and pressure.

! Programed by E.D. Cokelet, NOAA/PMEL, 20 Dec 2012
! Last modified 30 Jan 2014

! Code adapted from FORTRAN code in Fofonoff, N.P. and Millard, R.C., 1983. Algorithms for computation of fundamental properties of seawater, Unesco Technical Papers in Marine Science 44, pp. 1-58.

! Usage: go specific_heat_seawater_1980 sal temp pres spec_heat
!                                       $1   $2   $3     $4
! Where
! $1 = input salinity in psu (PSS - 78)
! $2 = input temperature in deg. C (ITS-90)
! $3 = input pressure in dbar
! $4 = output specific heat of seawater in J/(kg deg.C)

! REF: MILLERO ET AL,1973,JGR,78,4499-4507
! MILLERO ET AL, UNESCO REPORT NO. 38 1981 PP. 99-188.
! PRESSURE VARIATION FROM LEAST SQUARES POLYNOMIAL
! DEVELOPED BY FOFONOFF 1980.
! CHECK VALUE: CPSW = 3849.500 J/(KG DEG. C) FOR S=40 (PSS-78), T=40 DEG C (IPTS-68), PO=10000 DECIBARS
! go specific_heat_seawater_1980 40 `40/1.00024` 10000 spec_heat; list/prec=8 spec_heat


! Convert ITS-90 temperature to IPTS-68 temperature

let T_IPTS_68 = 1.00024*$2


! SPECIFIC HEAT CP0_CPSW1980 FOR P=0 (MILLERO ET AL, UNESCO REPORT NO. 38 1981)

let A1_CPSW1980 = ( (-1)*1.38385E-3*T_IPTS_68 + 0.1072763)*T_IPTS_68 - 7.643575
let B1_CPSW1980 = (5.148E-5*T_IPTS_68 - 4.07718E-3)*T_IPTS_68 + 0.1770383
let C1_CPSW1980 = (( (2.093236E-5*T_IPTS_68 - 2.654387E-3)*T_IPTS_68 + 0.1412855)*T_IPTS_68 - 3.720283)*T_IPTS_68 + 4217.4
let CP0_CPSW1980 = (B1_CPSW1980*($1^0.5) + A1_CPSW1980)*$1 + C1_CPSW1980


! CPl PRESSURE AND TEMPERATURE TERMS FOR S =0

let A2_CPSW1980 = (( (1.7168E-8*T_IPTS_68 + 2.0357E-6)*T_IPTS_68 - 3.13885E-4)*T_IPTS_68 + 1.45747E-2)*T_IPTS_68 - 0.49592
let B2_CPSW1980 = (((2.2956E-11*T_IPTS_68 - 4.0027E-9)*T_IPTS_68 + 2.87533E-7)*T_IPTS_68 - 1.08645E-5)*T_IPTS_68 + 2.4931E-4
let C2_CPSW1980 = ((6.136E-13*T_IPTS_68 - 6.5637E-11)*T_IPTS_68 + 2.6380E-9)*T_IPTS_68 - 5.422E-8
let CP1_CPSW1980 = ((C2_CPSW1980*($3/10) + B2_CPSW1980)*($3/10) + A2_CPSW1980)*($3/10)


! CP2_CPSW1980 PRESSURE AND TEMPERATURE TERMS FOR S > 0

let A3_CPSW1980 = ((( (-1)*2.9179E-10*T_IPTS_68 + 2.5941E-8)*T_IPTS_68 + 9.802E-7)*T_IPTS_68 - 1.28315E-4)*T_IPTS_68 + 4.9247E-3
let B3_CPSW1980 = (3.122E-8*T_IPTS_68 - 1.517E-6)*T_IPTS_68 - 1.2331E-4
let A4_CPSW1980 = (A3_CPSW1980 + B3_CPSW1980*($1^0.5))*$1
let B4_CPSW1980 = ((1.8448E-11*T_IPTS_68 - 2.3905E-9)*T_IPTS_68 + 1.17054E-7)*T_IPTS_68 - 2.9558E-6
let B5_CPSW1980 = (B4_CPSW1980 + 9.971E-8*($1^0.5))*$1
let C3_CPSW1980 = (3.513E-13*T_IPTS_68 - 1.7682E-11)*T_IPTS_68 + 5.540E-10
let C4_CPSW1980 = (C3_CPSW1980 - 1.4300E-12*T_IPTS_68*($1^0.5))*$1
let CP2_CPSW1980 = ((C4_CPSW1980*($3/10) + B5_CPSW1980)*($3/10) + A4_CPSW1980)*($3/10)

let $4 = CP0_CPSW1980 + CP1_CPSW1980 + CP2_CPSW1980
set variable/title="Specific Heat 1980"/units="J/(kg deg.C)" $4
```