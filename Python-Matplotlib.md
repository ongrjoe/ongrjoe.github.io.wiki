# Matplotlib
## Basic
* [Matplotlib 차트/플롯 그리기](http://pythonstudy.xyz/python/article/407-Matplotlib-%EC%B0%A8%ED%8A%B8-%ED%94%8C%EB%A1%AF-%EA%B7%B8%EB%A6%AC%EA%B8%B0)
* [Python - bigdata(pandas 기초)](https://nittaku.tistory.com/117)

## Constants
### Color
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
### tick 설정
```
axes.tick_params(axis='x',which='minor',direction='out',bottom=True,length=5)
``` 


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