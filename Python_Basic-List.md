* https://docs.python.org/ko/3/tutorial/datastructures.html
* https://wikidocs.net/14





***
# TIPS
### List 인지 확인하기
* https://m.blog.naver.com/PostView.nhn?blogId=smwu_codeit&logNo=220424905500&proxyReferer=http%3A%2F%2Fwww.google.com%2Furl%3Fsa%3Dt%26rct%3Dj%26q%3D%26esrc%3Ds%26source%3Dweb%26cd%3D1%26ved%3D2ahUKEwiS8OvD6uXiAhVMAogKHYl8B6wQFjAAegQIAhAB%26url%3Dhttp%253A%252F%252Fm.blog.naver.com%252Fsmwu_codeit%252F220424905500%26usg%3DAOvVaw2ZC90Ni4uvySUSNRTMW3TE
* `isinstance()`
```python
>>> names=['micheal','terry']
>>> isinstance(names,list)
True
```
### list element갯수?
* `len(list)`
### list에서 item이 몇개 있는지?
```python
>>> l = ["a","b","b"]
>>> l.count("a")
1
>>> l.count("b")
2
```
### list에서 중복된 item이 몇개씩 있는지 전부 확인
```python
>>> l = ["a","b","b"]
>>> [[x,l.count(x)] for x in set(l)]
[['a', 1], ['b', 2]]
>>> dict((x,l.count(x)) for x in set(l))
{'a': 1, 'b': 2}
```
모듈사용
```python
>>> from collections import Counter
>>> z = ['blue', 'red', 'blue', 'yellow', 'blue', 'red']
>>> Counter(z)
Counter({'blue': 3, 'red': 2, 'yellow': 1})
```
### list에서 item의 첫 index?
* `[1,2,3,4,1].index(3)`
### list에서 nth item만 뽑아내기
* range 이용
```
>>> l = range(165)
>>> l[0::10]
[0, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120, 130, 140, 150, 160]
```
* `(source_list[i] for i in xrange(0, len(source_list), 10))`
