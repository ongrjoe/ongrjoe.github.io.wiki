* Besttrack JSON 파일을 불러온다.
```python
#Load Best Track info
fname=fname_tjson('JTWCBEST','2017-10-16T00','2017','21','LAN')
print(fname)
tdict=read_tdict(fname)
```
* 변수 추출
```python
#variables
dates=iso2ts(tdict['date'])
press=[float(y) for y in tdict['pres']]
winds=[float(y) for y in tdict['wind']]
xlons=[float(y) for y in tdict['lon']]
ylats=[float(y) for y in tdict['lat']]
```
* 기압, 바람 plot
```python
#plt1.fig and axes
winsize=(8,4)
fig=plt.figure(figsize=winsize)
ax1=fig.add_subplot(111)
ax2=ax1.twinx()
#plt2.tick
xticks=np.arange(dates[0],dates[-1]+1,24*3600)
xticklabels=ts2iso(xticks)
ax1.set_xticks(xticks)
ax1.set_xticklabels(xticklabels)
fig.autofmt_xdate()
ax1.set_yticks(range(900,1011,10))
ax1.tick_params(axis='y',labelcolor='r')
ax2.set_yticks(range(0,141,10))
ax2.tick_params(axis='y',labelcolor='b')
#plt3.label
#ax1.set_xlabel('Time (UST)')
ax1.set_ylabel('Minimum Pressure (hPa)',color='r')
ax2.set_ylabel('Maximum Wind Speed (kt)',color='b')
#plt4.plot
ax1.plot(dates,press,'r.-')
ax2.plot(dates,winds,'b.--')
#plt5.show
plt.show()
```
* 태풍 트랙 plot
```python
#plt1.fig and axes
winsize=(4,6)
fig=plt.figure(figsize=winsize)
ax1=fig.add_subplot(111)
#plt2.tick
xticks=range(130,141,5)
xticklabels=[str(i)+'\N{DEGREE SIGN}E' for i in xticks]
yticks=range(10,41,5)
yticklabels=[str(i)+'\N{DEGREE SIGN}N' for i in yticks]
ax1.set_xticks(xticks)
ax1.set_xticklabels(xticklabels)
ax1.set_yticks(yticks)
ax1.set_yticklabels(yticklabels)
#plt3.label
ax1.set_xlabel('Longitude')
ax1.set_ylabel('Latitude')
#plt4.plot
ax1.plot(xlons,ylats,'k.--')
#plt5.show
plt.show()
```