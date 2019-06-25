# Ferret을 위한 des 파일 작성
## GLORYS daily nc 파일을 한 des 파일로 묶기
### nc 파일 목록 추출

```csh
#!/bin/csh

set des   = GLORY.des
set files = `ls --color=never NWP5/ADDNWP*.nc`
```
* ls 시 컬러가 들어간 경우 ansi code가 들어갈 수 있어서 `--color=never` 옵션을 넣어줌

### des 파일의 헤더 작성. time 의 unit 지정
```csh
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
```

### 시간정보 계산 (python의 datetime module 이용)
```csh
foreach f ($files)
set finfo = `basename $f | sed 's/[_-.]/ /g'` 
set yy = $finfo[2]
set mm = $finfo[3]
set dd = $finfo[4]
echo $yy $mm $dd
cat << EOF > delta.py
```
```python
from datetime import date
delta = date(int("$yy"),int("$mm"),int("$dd"))-date(1900,1,1)
print(delta.days) #day unit로 출력
```
```csh
EOF
set delta = `python delta.py`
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
```
* `sed 's/[_-.]/ /g'` 파일정보로 부터 시간정보 추출. 
* sed 명령어로 "-", "_", "."를 빈칸으로 변환. 
* g는 global. g를 안쓰면 한번만 실행함.


### des 파일의 footer 출력
```csh
cat << EOF >> $des
&STEPFILE_RECORD
   S_FILENAME         = '**END OF STEPFILES**'
/
EOF
```

