# 태풍정보 메타파일 ()을 ferret script로 변환
* 작업 디렉토리: `/md1202/UTIL/FERRET_scripts/typhoon`
### make_typhoon_jnl.csh
```csh
#!/bin/csh
set source = /md1203/TYPHOON/DATASET/JTWCBEST/DAT/2017/bwp252017.dat
set track = typhoon-201721-track.jnl
set text  = typhoon-201721-text.jnl

cat $source | sed 's/ //g' | awk 'BEGIN{printf("%s","let xtrack={")}{split($1,a,",");x=a[8]/10.;printf("%f,",x)}END{print "}"}' > $track
cat $source | sed 's/ //g' | awk 'BEGIN{printf("%s","let ytrack={")}{split($1,a,",");y=a[7]/10.;printf("%f,",y)}END{print "}"}' >> $track
echo "plot/ov/vs/nolab/line/thick=1/color=Black xtrack,ytrack" >> $track
echo "plot/ov/vs/nolab/symbol=27/thick=2/color=Black xtrack,ytrack" >> $track

cat $source | sed 's/ //g' | awk '{split($1,a,","); \
d=a[3];x=a[8]/10.;y=a[7]/10.; \
year=substr(a[3],1,4); mon=substr(a[3],5,2); day=substr(a[3],7,2); hour=substr(a[3],9,2); \
if(a[12]=="34"&&hour=="00")print "annotate/user/xpos=" x "/ypos=" y "/size=0.1/valign=0 -" mon "-" day "T00"}' > $text
```