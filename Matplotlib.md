# Matplotlib
## 문법
### for loop 반복문에 사용하는 range(), enumerate(), linspace(), linrange() 함수
* https://rfriend.tistory.com/tag/Python%20%EC%9D%BC%EC%A0%95%20%EA%B0%84%EA%B2%A9%EC%9D%98%20%EC%88%98%20%EC%83%9D%EC%84%B1%20%ED%95%A8%EC%88%98
### 시간함수
* epoch(1970-01-01T00부터의 초. default는 local timezone, **UTC아님**
* ISO format (YYYY-MM-DDTHH(:MM:SS)) 에서 datetime 변수로 변환 (UTC로 셋팅)
```python
def iso2dt(tlist):
    return [datetime.datetime.fromisoformat(t).replace(tzinfo=datetime.timezone.utc) 
            for t in tlist]
```
* datetime 변수, timestamp, ISO format 변환
```python
def dt2ts(tlist):
    return [t.timestamp() for t in tlist]
def ts2dt(tlist):
    return [datetime.datetime.utcfromtimestamp(t).replace(tzinfo=datetime.timezone.utc) 
            for t in tlist]
def dt2iso(tlist):
    return [datetime.datetime.isoformat(t)[0:13] for t in tlist]    
def dt2iso2(tlist):
    return [datetime.datetime.isoformat(t) for t in tlist]    
def iso2ts(tlist):
    dt=iso2dt(tlist)
    return dt2ts(dt)
def ts2iso(tlist):
    dt=ts2dt(tlist)
    return dt2iso(dt)
def ts2iso2(tlist):
    dt=ts2dt(tlist)
    return dt2iso2(dt)
```
* [Arrow module for time](https://stackabuse.com/converting-strings-to-datetime-in-python/)


## Constants
## Color
* https://matplotlib.org/examples/color/named_colors.html
* https://datascienceschool.net/view-notebook/d0b1637803754bb083b5722c9f2209d0/ (컬러, 마커, 선스타일 등)



## TIPS
### 각도 기호 
* https://stackoverflow.com/questions/3215168/how-to-get-character-in-a-string-in-python
### X축 시간 라벨 기울이기
* https://stackoverflow.com/questions/26700598/matplotlib-showing-x-tick-labels-overlapping-despite-best-efforts
### 레전드에 여러변수 한번에 표시
* https://stackoverflow.com/questions/5484922/secondary-axis-with-twinx-how-to-add-to-legend
### Multiple Yaxis
* https://matplotlib.org/3.1.0/gallery/ticks_and_spines/multiple_yaxis_with_spines.html
* 


## Examples
### 갤러리 
* https://matplotlib.org/3.1.0/gallery/index.html
### Plots with different scales (여러 y축)
* https://matplotlib.org/gallery/api/two_scales.html
![](https://matplotlib.org/_images/sphx_glr_two_scales_001.png)
```python
import numpy as np
import matplotlib.pyplot as plt

# Create some mock data
t = np.arange(0.01, 10.0, 0.01)
data1 = np.exp(t)
data2 = np.sin(2 * np.pi * t)

fig, ax1 = plt.subplots()

color = 'tab:red'
ax1.set_xlabel('time (s)')
ax1.set_ylabel('exp', color=color)
ax1.plot(t, data1, color=color)
ax1.tick_params(axis='y', labelcolor=color)

ax2 = ax1.twinx()  # instantiate a second axes that shares the same x-axis

color = 'tab:blue'
ax2.set_ylabel('sin', color=color)  # we already handled the x-label with ax1
ax2.plot(t, data2, color=color)
ax2.tick_params(axis='y', labelcolor=color)

fig.tight_layout()  # otherwise the right y-label is slightly clipped
plt.show()
```
### Text in Matplotlib Plots (타이틀, text, label)
* https://matplotlib.org/3.1.0/tutorials/text/text_intro.html
![](https://matplotlib.org/3.1.0/_images/sphx_glr_text_intro_001.png)
```python
import matplotlib
import matplotlib.pyplot as plt

fig = plt.figure()
fig.suptitle('bold figure suptitle', fontsize=14, fontweight='bold')

ax = fig.add_subplot(111)
fig.subplots_adjust(top=0.85)
ax.set_title('axes title')

ax.set_xlabel('xlabel')
ax.set_ylabel('ylabel')

ax.text(3, 8, 'boxed italics text in data coords', style='italic',
        bbox={'facecolor': 'red', 'alpha': 0.5, 'pad': 10})

ax.text(2, 6, r'an equation: $E=mc^2$', fontsize=15)

ax.text(3, 2, 'unicode: Institut für Festkörperphysik')

ax.text(0.95, 0.01, 'colored text in axes coords',
        verticalalignment='bottom', horizontalalignment='right',
        transform=ax.transAxes,
        color='green', fontsize=15)


ax.plot([2], [1], 'o')
ax.annotate('annotate', xy=(2, 1), xytext=(3, 4),
            arrowprops=dict(facecolor='black', shrink=0.05))

ax.axis([0, 10, 0, 10])

plt.show()
```