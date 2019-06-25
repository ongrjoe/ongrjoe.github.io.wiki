# Vertical Velocity
* Convergence: Negative Divergence is sometimes called convergence. 
```
let div = (-1)*(u_0[x=@ddc]+v_0[y=@ddc])   !Divergency
let we_0 = div[z=@iin]                     !Eulerian Vertical Velocity
```

# Relative vorticity
* +: CCW, Cyclonic (반시계, 북반구) 
* -: CW, anti-cyclonic (시계방향)
```
let rvort_0 = (v_0[x=@ddc]-u_0[y=@ddc])    !Z-component of relative vorticity
```































# Ch. 13 Ahrens - Vorticity
[http://www.atmos.albany.edu/facstaff/landin/f211/Vorticity.html](http://www.atmos.albany.edu/facstaff/landin/f211/Vorticity.html)
* VORTICITY:  a measure of SPIN, defined as TWICE the angular rateof rotation of an object about a vertical axis (e.g., ice skater; Figure 13.18).
* EARTH VORTICITY:  the spin imparted to the air by the rotating Earth (rotationaround a local vertical); is dependent on LATITUDE 
* Air parcels do not spinabout their local vertical at the Equator(Earth vorticity = "0"); parcels have maximumspin about their vertical axis at the poles. Figure 13.19
* EARTH VORTICITY = 2 x (Rate ofRotation of Earth) x sin (Latitude)  
* Rate of Rotation of Earth =2 x "pie" radians per 24 hours = 7.27 x 10-5radians/sec
* In comparison, an old vinyl recordalbum spinning at 33.3 revolutions per minute would translateto roughly: 7 radians/sec
* By convention, Earth Vorticityis defined to be "cyclonic" and is a "+"number
* RELATIVEVORTICITY: the counter-clockwise (CCW) or clockwise (CW) circulation of weathersystems. CCW (cyclonic) rotation is considered "+"... same as Earth; CW (anticyclonic) rotation isconsidered to be "-"; consists of two parts:  relative vorticity due to curved flow and that due to wind shear.
* RELATIVE VORTICITY DUE TOCURVED WIND FLOW:  parcels acquire relative vorticity when theyencounter curved flow; CCW spin (cyclonically, "+")through the base of a trough; CW spin (anticyclonically, "-") through the crest of a ridge. Figure 13.20
* RELATIVE VORTICTY DUE TO WINDSHEAR: parcels acquire relative vorticity when they encounter horizontal differences in wind speeds; CCW spin(cyclonically, "+") when the wind speeds are greater tothe south of the parcel; CW spin (anticyclonically, "-") when the wind speeds are greater to the north of the parcel.(Sometimes referred to as: "shear vorticity.") Figure13.21
* ABSOLUTEVORTICITY: the sum of EARTH VORTICITY plusRELATIVE VORTICITY
* Absolute Vorticity is almostalways a "+" number because Earth Vorticity is usuallymuch greater than negative (anticyclonic ) relative vorticity(i.e., PLANET spin versus PARCEL spin).
* Note: ABSOLUTE VORTICITYis the "vorticity" that is plotted on a 500 mbconstant pressure chart; the "vort maxes" are marked withan "X" and the "vort mins" are markedwith an "N".
* An increaseof absolute vorticity is related to upper-level convergence.
* An decreaseof absolute vorticity is related to upper-level divergence.
* Figure 13.23illustrates how vorticity, vertical air motions and surface stormdevelopment are all linked together.
* LEECYCLOGENESIS:  the development of a lee-of-the-mountaintrough.
* POTENTIALVORTICITY (PV) = ABSOLUTE VORTICITY (earth + relative) /DEPTH 
* PV isCONSERVED
* Asair flows up and over a mountain barrier, it's depth shrinksdue to the air being squeezed between the mountain top and thetropopause. Since earth vorticity remains constant, the relative vorticity must decrease to compensate,therefore becoming negative, causing the air to turn anticyclonically.
* As the air descends the leemountain slope, the columnstretches. Once again, if the depth increases,so must the relative vorticity, which must also increase(PV is conserved). This causes the air to now turn cyclonically, thus creating a trough of low pressureknown as a "lee-side low."