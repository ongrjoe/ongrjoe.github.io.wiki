### psfc이용 (간단)
```
let mask = if lu_index eq 17 then 1 else 0/0 
let mask2 = mask*mask[x=@SHF:1]*mask[x=@SHF:-1]*mask[y=@SHF:1]*mask[y=@SHF:-1] 
let pmsl = psfc*mask2/100
``` 
* sea mask를 구한다. 
* Missing을 좌우로 확장 
* psfc와 곱한다.

### 최소값 및 위치 계산
```
let pmin = pmsl[x=@min,y=@min]
let pmin0 = pmsl-pmin
let ic = pmin0[x=@loc:0]
let jc = pmin0[y=@loc:0]
let ic1 = ic[j=@min]
let jc1 = jc[i=@min]

let xc = xlong[i=`ic1`,j=`jc1`]
let yc = xlat[i=`ic1`,j=`jc1`]
```
